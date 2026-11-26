# Architecture finale – Quote API

## 1. Problèmes du système actuel

| Problème | Conséquence | Correction |
|---|---|---|
| PostgreSQL tourne dans le conteneur de l'app, données dans la couche inscriptible du conteneur | Un redémarrage ou un redéploiement efface toutes les citations | Pod PostgreSQL séparé avec un PersistentVolumeClaim + sauvegardes |
| Un seul Pod d'app + stratégie `Recreate`, aucune sonde | Coupure à chaque crash et à chaque mise à jour ; un Pod cassé reçoit quand même du trafic | 3 réplicas, `RollingUpdate`, sondes readiness et liveness |
| Identifiants de la base commités dans le manifeste | Mot de passe exposé dans l'historique Git | Secret Kubernetes créé hors de Git, référencé avec `secretKeyRef` |
| Aucune limite de ressources | Un Pod peut saturer tout le nœud | Requests et limits CPU/mémoire |
| Un seul nœud, un seul disque, aucune sauvegarde testée | Perdre la VM ou le disque = tout perdre | Plusieurs nœuds + sauvegardes hors du cluster avec restauration testée |

## 2. Architecture de production

- **App :** Deployment `quote-app`, 3 réplicas sur des nœuds différents, readiness probe sur `/health`, requests/limits.
- **Service :** ClusterIP `quote-app`, exposé aux utilisateurs via un Ingress.
- **Déploiement :** `RollingUpdate` avec `maxUnavailable: 0`, `maxSurge: 1` – un nouveau Pod doit être Ready avant qu'un ancien soit supprimé.
- **Base de données :** PostgreSQL dans son propre Pod (StatefulSet), Service `quote-db:5432`, données sur une PVC.
- **Secrets :** `quote-db-secret` créé avec `kubectl create secret` (ou un gestionnaire de secrets), jamais commité ; les Pods utilisent `secretKeyRef`.
- **Sauvegarde :** CronJob `pg_dump` chaque nuit, copié sur un stockage **hors** du cluster ; restauration testée régulièrement.
- **Limites de panne :**
  - **Un Pod tombe :** le ReplicaSet le recrée, le Service envoie le trafic aux autres réplicas. Aucune perte de données (l'app est sans état, les données de la base sont sur la PVC).
  - **La VM / le nœud est perdu :** les Pods de l'app sont replanifiés sur d'autres nœuds. La base est indisponible jusqu'à ce qu'elle redémarre ailleurs avec son stockage, ou soit restaurée.
  - **Le disque est perdu :** la PVC disparaît. **Une PVC n'est pas une sauvegarde** : seule la sauvegarde hors cluster permet de récupérer les données.
  - Plusieurs réplicas sur un seul nœud ne suppriment pas la dépendance à ce nœud.

Parties vérifiées dans mon Lab 52 : Pod PostgreSQL séparé avec la PVC `quote-db-data`, référence au Secret, 3 réplicas de l'app, citation conservée après remplacement du Pod de la base.

### Diagramme (pointillés = proposé)

```mermaid
flowchart LR
    U[Utilisateurs] --> ING[Ingress]:::proposed
    ING --> SVC[Service quote-app]
    SVC --> A1[Pod app nœud 1]
    SVC --> A2[Pod app nœud 2]:::proposed
    SVC --> A3[Pod app nœud 3]:::proposed
    A1 --> DBS[Service quote-db]
    A2 --> DBS
    A3 --> DBS
    DBS --> DB[Pod PostgreSQL]
    DB --- PVC[(PVC)]
    SEC[Secret] -.-> A1
    SEC -.-> DB
    DB --> BK[(Sauvegarde hors cluster)]:::proposed

    classDef proposed stroke-dasharray: 5 5
```

## 3. Stratégie d'exploitation

- **Montée en charge :** ajouter des réplicas de l'app (à la main ou avec un HorizontalPodAutoscaler) ; la base monte en charge verticalement (plus de CPU/RAM).
- **Mises à jour sûres :** rolling update, vérification avec `kubectl rollout status` et un vrai test d'insertion/lecture. Si la nouvelle version est mauvaise : `kubectl rollout undo`. Le rollback ne restaure que le modèle de Pod – **il ne restaure pas le contenu de la base et n'annule pas les migrations de schéma**, donc on fait une sauvegarde avant tout changement de schéma.
- **Détection des pannes :** sondes readiness/liveness, nombre de redémarrages des Pods, suivi du taux d'erreur et de la latence, alerte si une sauvegarde échoue.
- **Qui répare quoi :** le ReplicaSet recrée les Pods, le kubelet redémarre les conteneurs en échec, le scheduler déplace les Pods d'un nœud mort. Les données perdues ou corrompues, la perte du disque ou de la VM nécessitent toujours une restauration de sauvegarde ou une reconstruction de l'infrastructure.

## 4. Point le plus faible

**L'instance PostgreSQL unique.** Tous les réplicas de l'app en dépendent : sous forte charge ou si son nœud tombe, tout le service s'arrête. Ajouter un réplica en streaming sur un autre nœud corrigerait cela, mais au prix de plus de complexité (bascule, retard de réplication, plus de stockage).
