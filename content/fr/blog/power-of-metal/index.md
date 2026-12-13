---
title: "La puissance du bare metal"
subtitle: "Gérer efficacement des serveurs dédiés"
description: "Retour d'expérience réussi sur le déploiement et la gestion d'une vaste infrastructure sur serveurs dédiés"
date: 2019-06-07
aliases: ["/power-of-metal/"]
---

Ces derniers temps, j'ai lu de nombreux articles et récits sur Docker, l'orchestration de conteneurs et le déploiement de microservices,
expliquant comment ces technologies ont sauvé la mise et fait gagner un temps précieux à telle ou telle entreprise. Bien que je sois sincèrement convaincu que les conteneurs, les microservices
et l'orchestration de conteneurs sont d'excellents outils, je défends toujours une règle simple : le bon outil pour la bonne tâche.
Voici un projet DevOps sur lequel nous avons récemment travaillé pour Mouseflow et qui illustre parfaitement cette règle.

---

## Un peu de contexte sur le projet

Plus de 500 serveurs Linux et Windows hébergés dans deux datacenters. La majorité des applications sont développées en .NET, avec moins de 10 services, dont certains sont extrêmement sollicités et d'autres moins ;
HBase est la base de données principale, ElasticSearch stocke les séries de données, nous utilisons Ansible pour déployer les serveurs et bien sûr OddEye pour la supervision.

Nous utilisons TeamCity pour le build et MSDeploy pour déployer nos applications .NET sur les serveurs Windows. En général,
un déploiement prend moins de 10 minutes et, bien entendu, le service reste en ligne pendant toute la procédure, sans aucune interruption.

---

## Quels sont les objectifs ?

- Aucun point de défaillance unique (SPOF)
- Performances maximales
- Moins de serveurs (nous en avons déjà plus de 500)
- Gestion simplifiée de l'infrastructure
- Anticipation maximale des incidents potentiels
- Automatisation maximale des tâches
- Temps de maintenance minimal par machine et sur l'ensemble de l'infrastructure

Beaucoup diront que la seule solution — ou du moins la plus optimale — pour atteindre ces objectifs consiste à déployer des conteneurs Docker,
à les orchestrer avec Kubernetes, ou tout au moins à passer sur AWS et commander des dizaines d'instances cloud. Mais l'un de nos objectifs est d'atteindre des « performances maximales ».
Cela signifie que nous devons être au plus près du matériel : les instances cloud soumises aux « voisins bruyants » (noisy neighbors) ne sont donc pas une option pour nous.

## Se rapprocher du matériel avec le bare metal

Les conteneurs constituent probablement le moyen le plus performant de virtualiser des environnements, mais chaque couche d'abstraction entraîne une perte de performance,
minime peut-être, mais réelle. De plus, ni Hadoop/HBase ni ElasticSearch, qui sont nos services principaux, ne s'accommodent très bien des conteneurs.
La meilleure solution reste donc de travailler avec des serveurs dédiés. Le fait est que beaucoup oublient les outils éprouvés de longue date,
et oublient que la plupart de ces outils sont toujours utilisés par les plus grands acteurs.

Nous ne voulons pas gaspiller des centaines d'heures-hommes ni mobiliser une armée pour gérer ces serveurs.
Nous voulons le faire efficacement avec une petite équipe. Comment y parvenir ? Il nous fallait un datacenter fiable fournissant de bons serveurs à des tarifs raisonnables aux États-Unis et en Europe.
Après quelques recherches, nous avons choisi de travailler avec Leaseweb.

Une tâche importante incombe au personnel local des datacenters avec lesquels nous collaborons : ils doivent livrer les serveurs avec les paramètres KVM définis par nos soins,
afin que nous disposions d'un accès hors bande aux machines en cas de problème ou de perte de connexion SSH avec le système d'exploitation.
Nous avons commandé un premier lot de baies et de serveurs et commencé à configurer notre système. La première étape a consisté à créer un serveur TFTP contenant les images d'installation,
incluant quelques configurations de base et nos clés SSH. Une fois cela en place, nous pouvions démarrer la machine via PXE et y installer automatiquement le système d'exploitation.

### La procédure de livraison des serveurs est la suivante :

- Nous demandons au datacenter de livrer un certain nombre de serveurs et de configurer les KVM avec les adresses IP souhaitées
- Une fois les serveurs livrés, nous les mettons sous tension via KVM et les démarrons via PXE
- Après quelques minutes, le système d'exploitation est installé et prêt à l'emploi

Une fois le système d'exploitation de base installé et configuré, nous devons déployer les logiciels et les services.
La majorité de nos serveurs exécutent HDFS/HBase ou ElasticSearch. L'objectif est donc d'automatiser le processus d'installation et de configuration.
Il ne nous a pas fallu longtemps pour choisir Ansible comme outil d'automatisation privilégié.
La raison de ce choix était évidente : Ansible repose sur SSH et ne nécessite l'installation d'aucun agent sur les systèmes cibles.
Comme nous installons les clés SSH lors du déploiement de l'OS, il ne reste rien à faire sur les machines finales pour les utiliser comme clients Ansible.
Nous avons installé Ansible sur la machine principale et créé plusieurs playbooks pour automatiser les installations de HDFS/HBase et d'ElasticSearch.

Comme je l'ai mentionné plus haut, bon nombre de nos applications tournent sous .NET sur Windows ; notre équipe de développement utilise donc MSDeploy pour assurer le déploiement des applications.
Lorsque nous migrerons vers .NET Core sur Linux, ce qui figure sur notre feuille de route, nous créerons également plusieurs playbooks Ansible à cet effet.


### Notre équipe :
- 2x DevOps
- 4x Supervision (assurant une surveillance humaine 24/7/365 en roulement)

### Ce qui a été livré :

- Plus de 500 serveurs
- Plus de 2 Po de données HBase
- Plus de 50 milliards de documents dans ElasticSearch

Mon message n'est pas nouveau : choisissez le bon outil pour la bonne tâche, ce qui est à la mode n'est pas forcément le mieux adapté à votre cas.
Et bien sûr, il est tout à fait possible de piloter un monstre bare metal avec une micro-équipe.

[**L'article original**](https://blog.leaseweb.com/2019/06/07/the-power-of-bare-metal/)
