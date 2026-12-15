---
title: "Transplantation cérébrale de ScyllaDB"
subtitle: "Migration non standard d'un cluster ScyllaDB"
description: "Migrer un cluster ScyllaDB lorsque les outils de réplication traditionnels sont hors jeu"
date: 2026-11-20
aliases: ["/scylla-migrate/"]
---

Avez-vous déjà essayé de migrer un cluster ScyllaDB lorsque les outils de réplication traditionnels sont hors jeu ?

J'ai joué les « savants fous » et réalisé ce que j'appelle une greffe de cerveau de cluster.

L'idée : copier les fichiers de données bruts pendant que le cluster source continue de tourner, puis basculer avec un temps d'arrêt minimal.

Risqué ? Oui. Fou ? Assurément. Mais cela a fonctionné — trois fois de suite. Voici comment j'ai procédé, pourquoi je n'avais pas d'autre choix et ce que j'en ai retenu.

Parfois, les méthodes de migration traditionnelles ne fonctionnent tout simplement pas.
C'est la situation dans laquelle je me suis retrouvé lors du déplacement d'un cluster ScyllaDB exécuté dans un environnement Kubernetes managé.
La connectivité bidirectionnelle entre l'ancien et le nouveau cluster était impossible, ce qui m'a obligé à sortir des sentiers battus.

Après quelques expérimentations, j'ai réussi ce que j'appelle désormais la **migration par « greffe de cerveau »**.
Ce n'est pas la méthode officielle, mais elle a fonctionné — et étonnamment bien.

J'ai migré une base de données de production avec un temps d'arrêt aussi réduit que possible et une cohérence des données de 100 %.


![ScyllaDB](scylladb.jpg)

---

## Le défi

Normalement, les migrations ScyllaDB s'appuient sur des outils comme `sstableloader` ou sur la réplication entre clusters.
Mais lorsque votre cluster tourne dans un Kubernetes managé, les restrictions réseau et de connectivité peuvent compliquer la tâche.
Dans mon cas, il était impossible de relier directement l'ancien et le nouveau cluster dans les deux sens.

Il ne me restait qu'une idée folle : et si je copiais simplement **tout le cerveau** du cluster —
tous les fichiers de données, les commitlogs et l'état du système — dans un cluster flambant neuf, avant de le ramener prudemment à la vie ?

---

## Les étapes de la migration

Voici comment cela s'est déroulé :

## Préparer le cluster de destination
Il s'agit d'une copie poste à poste (un pour un) : les clusters source et destination doivent donc comporter le même nombre de nœuds et une configuration identique.
- **Installer le cluster de destination.** Suivez la documentation officielle de Scylla pour installer un cluster tout neuf.
- **Configuration.** Le paramètre le plus critique est le nom du cluster (`cluster_name`). Assurez-vous que les clusters source et destination portent exactement le même nom dans leur fichier de configuration.
- **Arrêter la destination.** Arrêtez tous les nœuds du cluster de destination et supprimez **TOUS** les répertoires de données.

### 1. Copie rsync complète
J'ai commencé par un `rsync` un pour un de toutes les données Scylla du cluster source vers le cluster de destination.
Cela a pris du temps (rien de surprenant vu la taille du jeu de données), mais la procédure était simple.
Point essentiel : le cluster source est resté en ligne et a continué à servir les applications pendant toute l'opération.
Voici les commandes `rsync` exactes que j'ai utilisées, en supposant une migration de 3 nœuds :

```shell
On source node1: rsync -val --exclude 'commitlog/*' /var/lib/scylla/* destinationsrv1:/var/lib/scylla
On source node2: rsync -val --exclude 'commitlog/*' /var/lib/scylla/* destinationsrv2:/var/lib/scylla
On source node3: rsync -val --exclude 'commitlog/*' /var/lib/scylla/* destinationsrv3:/var/lib/scylla
```

### 2. Passes rsync incrémentales
Après ce premier transfert massif, j'ai exécuté plusieurs passes `rsync` incrémentales. Chacune était beaucoup plus rapide que la précédente,
car seules les données modifiées devaient être copiées. Là encore, le cluster source continuait de fonctionner pendant cette étape :
l'interruption de service était donc toujours nulle.

### 3. La bascule
Au moment de basculer, j'ai arrêté les applications qui pointaient vers l'ancien cluster.
Le cluster source était techniquement toujours actif, mais ne recevait plus aucun trafic.
C'était le moment officiel de l'« interruption de service ».

### 4. Démarrage du nouveau cluster
Côté destination, j'ai d'abord démarré le nœud seed, attendu qu'il soit opérationnel,
puis démarré les autres nœuds un par un. Cette étape a demandé un peu de patience.
Les journaux étaient verbeux avec d'étranges messages système, mais tous les nœuds ont fini par se stabiliser et passer en ligne.

### 5. Validation du cluster
Une fois tous les nœuds démarrés, `nodetool status` a confirmé que le nouveau cluster était sain.
J'ai pu me connecter avec `cqlsh`, interroger plusieurs tables et constater la présence des données réelles.

### 6. Réparation
Pour garantir une cohérence parfaite, j'ai exécuté `nodetool repair` sur chaque nœud de destination, un par un.
C'est une opération classique de maintenance de cluster, et elle s'est terminée sans erreur.

### 7. Arrêt définitif de la source
Une fois certain que le cluster de destination fonctionnait correctement, j'ai définitivement arrêté l'ancien cluster hébergé sur Kubernetes.

### 8. Souvenirs fantômes (l'étape finale)
Comme nous avons procédé à une greffe de cerveau, le nouveau système conserve des « souvenirs fantômes » des anciens nœuds du cluster.
`nodetool status` affiche un cluster propre ne contenant que les nouveaux nœuds ; vous pouvez lire et écrire des données, mais il est impossible d'effectuer des modifications de métadonnées, d'ajouter ou de supprimer des nœuds.
La raison est qu'il subsiste des informations concernant les nœuds du cluster source, qui n'existent plus mais auxquels Scylla tente encore de se connecter pour récupérer des informations.
Les messages symptomatiques dans les logs ressemblent à ceci :
```plaintext
scylla:  [shard  0:main] raft_group_registry - (rate limiting dropped 2999 similar messages) Raft server id d9756728-be49-4cbf-8e2c-417aa8b917c1 cannot be translated to an IP address.
scylla:  [shard  0:main] raft_group_registry - (rate limiting dropped 2999 similar messages) Raft server id e671084b-c41f-4eec-a73c-4c2eaf48ac38 cannot be translated to an IP address.
scylla:  [shard  0:main] raft_group_registry - (rate limiting dropped 2999 similar messages) Raft server id 96edc6f8-4e36-4044-ab53-c0a95a3873f7 cannot be translated to an IP address.
```
**Solution**

Surveillez les logs pour repérer ce type de messages et exécutez `nodetool removenode ID` sur n'importe quel nœud membre du cluster.

```shell
nodetool removenode d9756728-be49-4cbf-8e2c-417aa8b917c1
nodetool removenode e671084b-c41f-4eec-a73c-4c2eaf48ac38
nodetool removenode 96edc6f8-4e36-4044-ab53-c0a95a3873f7
```
En cas de succès, rien ne s'affiche sur la sortie standard (`stdout`).
**Continuez à surveiller les logs et supprimez tous les nœuds fantômes.**

## **Récupération manuelle et réinitialisation de Raft.**
Cette procédure est nécessaire car les nœuds ont changé d'identifiant (ID), mais la base de données Raft n'a pas été purgée.
Même après avoir supprimé les nœuds fantômes comme décrit ci-dessus, votre cluster conservera très probablement d'anciens nœuds dans Raft.
Une suppression manuelle est donc indispensable.

Durant cette opération, votre cluster subira un redémarrage progressif (rolling restart) et sera placé en mode **RECOVERY**.

### Procédure
1. Exécutez la requête suivante sur chaque nœud actif du cluster, par exemple via `cqlsh` :
```sql
cqlsh> UPDATE system.scylla_local SET value = 'recovery' WHERE key = 'group0_upgrade_state';
```
2. Effectuez un redémarrage progressif (rolling restart) de vos nœuds actifs.
3. Vérifiez que tous les nœuds sont bien passés en mode RECOVERY au redémarrage ; recherchez l'un des messages suivants dans leurs logs :
```shell
group0_client - RECOVERY mode.
raft_group0 - setup_group0: Raft RECOVERY mode, skipping group 0 setup.
raft_group0_upgrade - RECOVERY mode. Not attempting upgrade.
```
4. Supprimez tous vos nœuds morts à l'aide de la procédure de suppression de nœud.
5. Supprimez les données existantes du cluster Raft en exécutant les requêtes suivantes sur chaque nœud actif du cluster, par exemple via `cqlsh` :
```sql
cqlsh> TRUNCATE TABLE system.topology;
cqlsh> TRUNCATE TABLE system.discovery;
cqlsh> TRUNCATE TABLE system.group0_history;
cqlsh> DELETE value FROM system.scylla_local WHERE key = 'raft_group0_id';
```
6. Assurez-vous que le schéma est synchronisé dans tout le cluster en exécutant `nodetool describecluster` sur chaque nœud et en vérifiant que la version du schéma est identique partout.
7. Nous pouvons maintenant quitter le mode RECOVERY. Sur chaque nœud actif, exécutez la requête suivante :
```sql
cqlsh> DELETE FROM system.scylla_local WHERE key = 'group0_upgrade_state';
```
8. Effectuez un redémarrage progressif de vos nœuds actifs.
9. La procédure de mise à niveau Raft va redémarrer de zéro. Vérifiez qu'elle se termine avec succès.

---

## Pourquoi cela a fonctionné
À première vue, cette approche semble risquée : copier des fichiers de données et des commitlogs à chaud pendant que le cluster source tourne encore. Pourtant,
l'architecture de Scylla et son modèle de cohérence à terme (eventual consistency) l'ont rendue étonnamment résiliente.

En synchronisant de manière répétée les données et les commitlogs, puis en réparant le nouveau cluster après son démarrage,
j'ai obtenu une copie propre et parfaitement opérationnelle. C'est un peu comme mettre un cerveau en pause,
le transférer dans un nouveau corps, puis le faire repartir.

---

## Leçons retenues

- **Ce n'est pas la méthode officielle.** C'était une bidouille pragmatique, pas une procédure documentée. Si vous pouvez utiliser `sstableloader` ou une réplication classique, privilégiez cette voie.
- **Le rsync incrémental sauve la mise.** Chaque passe était plus rapide et m'a donné l'assurance que la bascule finale se déroulerait sans accroc.
- **Attendez-vous à des logs verbeux.** Ne paniquez pas si les nouveaux nœuds émettent beaucoup d'erreurs au démarrage. Laissez-les se stabiliser.
- **La réparation est obligatoire.** Exécuter `nodetool repair` à la fin garantit la cohérence sur l'ensemble du nouveau cluster.

---

## Le mot de la fin

Recommanderais-je cette approche à tout le monde ? Probablement pas.
Mais dans des environnements contraints, il faut parfois sortir des sentiers battus.
Pour moi, la « greffe de cerveau » a fonctionné — trois fois de suite, avec des résultats constants.

C'est l'une de ces histoires de migration vécues qui méritent d'être partagées.
Si vous êtes un jour bloqué sans voie de migration classique, ce récit vous donnera peut-être un peu d'inspiration (et de courage) pour tenter quelque chose de non conventionnel.

---

✅ En bref (TL;DR) : J'ai migré un cluster ScyllaDB en transférant ses données et ses commitlogs par rsync vers un nouveau cluster,
en le démarrant, en le réparant et en basculant les applications — une « greffe de cerveau » pragmatique qui a fonctionné lorsque les outils standards n'étaient pas envisageables.
