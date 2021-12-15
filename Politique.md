## Introduction

En cas d'attaques, de catastrophe naturelle, panne matérielle, d'effacement volontaire ou encore erreur humaine, les serveurs, disques durs, ... peuvent se retrouver partiellement ou totalement détruits. <br> </br>
Le RTO et RPO interviennent lors du plan de reprise d'activité qui répertorie les étapes à effectuer pour reconstruire le service informatique et remettre en route les applications nécessaires à l'activité de l'entreprise.

## DRP (Plan de reprise d'activité)

Le plus important est de tout anticiper et d’avoir une vision d’ensemble la plus complète possible pour mieux maîtriser les imprévus.

### Activités critiques qui doivent absolument être continuées

Dans le cas de notre application, l'activité la plus importante reste la reconnaissance faciale qui est directement liée à l'ouverture d'une porte. 

### Recensement de tous les risques
 
Notre server se situant en France chez OVH, les risques les plus importants sont les incendies (comme en mars 2021) ou encore les inondations et autres catastrophes naturelles. 
 
## RTO (Durée d’interruption maximale admissible)

Il s’agit de la durée maximale d’interruption que l'entreprise peut supporter, avant que la situation ne devienne vraiment critique. Ce temps d’interruption se comptabilise entre le moment où la ressource informatique ne fonctionne plus et la reprise normale de l’activité.

Etant donné notre projet, si notre serveur tombe en panne, cela rend l'accès à l'application web impossible. C'est pourquoi la mise en place d'un serveur backup serait très utile dans ce cas-ci.

## RPO (Perte de données maximale admissible)

Une activité contrainte à une sauvegarde complète de la base de données une fois par jour possède un RPO de 24 h. Cette donnée peut varier selon l'importance des données et la fréquence à laquelle elles sont modifiées. <br></br>
Dans notre cas, les modifications les plus importantes se font sur les membres de l'entreprise (changement de grades, ajout de membre, suppression, ...) si nous réalisons une sauvegarde par jour, la perte de données ne risque pas d'être conséquente.

## Mise en place 

Tout ceci peux facilement se mettre en place grâce à divers logiciels tels que  Microsoft Azure Backup, Beemo Data Safe Restore,  UCover by Nuabee, ...