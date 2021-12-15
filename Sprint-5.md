Scrum Master du Sprint : *Clémentine Sacré*

## Sprint Planning Meeting - _Corentin Dallenogare_ : 

### US choisies & heures totales
34: En tant qu’utilisateur, je souhaite pouvoir retrouver l’ensemble de mes photos enregistrées dans un endroit approprié afin de choisir si je garde celles-ci ou non.<br>
```Durée : 12h```<br>
24: En tant qu'utilisateur, je souhaite pouvoir créer des utilisateurs afin qu'ils puissent avoir accès ou non à l'établissement <br>
```Durée : 5h```<br>
36: En tant qu'utilisateur, je souhaite avoir la possibilité de recevoir une notification en fonction du grade se trouvant devant une certaine caméra afin de savoir que cette personne n'est pas supposée être là. <br>
```Durée : 10h```<br>
39: En tant qu’utilisateur, je souhaite pouvoir supprimer les photos enregistrées afin d'économiser de l'espace de stockage <br>
```Durée : 3h```<br>
45: En tant qu'utilisateur, je souhaite avoir la possibilité de trier les grades afin de retrouver facilement le grade que je souhaite <br>
```Durée : 3h```<br>


<br>
[[TOTAL|]] = 33h

<h6>Les descriptions des différentes US sélectionnées peuvent être retrouvées sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/User-Stories]].</h6>

### Aspects intéressants du déroulement

Le but de ce sprint est de terminer les dernières us stories. Nous avons également décidé le supprimer les us stories n'ayant pas d'intéret.<br>
Différentes pages ont été rajoutées dans notre wiki, tel que la page RSE et sécurité WAF. <br>
Le schéma réseau a également été corrigé afin de répondre aux exigences demandées.<br>
En cette fin de sprint, nous espérons avoir fini la majoritée des fonctionnalitées de base de notre application (MVP).

## Daily Scrum Meeting - _Clémentine Sacré_ : 

### Comment avez-vous communiqué entre vous durant le sprint ? Quand ? Qui ? Pour le Daily Scrum et en dehors ?

#### Communication dans le groupe
Comme depuis le début du projet, nos différents canaux de communications sont Discord, Messenger, ou encore oralement. 

#### Quand ?

Nous discutons pratiquement tous les jours du projet, généralement par petit groupe étant sur une même tâche. Malgré tout, la quantité de travail diminuant ces dernières semaines, les communications se font plus rares. Concernant le Daily Scrum

### Qui ?

Tout le monde participe aux discussions, quelle que soit la plateforme.

### Avez-vous eu l'occasion d'organiser parfois des Daily Scrum Meetings ? Alternatives ?

Nous avons réussi à nous voir à raison de une fois par semaine afin de réaliser un Daily Scrum Meeting, ce qui fait 2 réunions au cours du Sprint 5, s'étalant sur 2 semaines. Cela n'aurait servi à rien de se voir plus, étant donné que chacun d'entre nous est occupé avec d'autres cours, la quantité de travail a donc diminué pour ce sprint.
Nous avons également pu réaliser une réunion intermédiaire, après notre coaching du jeudi, afin de clarifier certains points et certaines questions en suspens.

Les daily scrum :

Mercredi 10 novembre : Topo sur ce qui a été réalisé, rappel sur les différentes parties du wiki à remplir et distribution de ces tâches.

Mercredi 24 novembre : Topo sur ce qui a été réalisé, préparation de la démo de jeudi 25/11 (ce qui va être montré, dit ainsi que nos éventuelles questions).

S'agissant d'un groupe qui fonctionne généralement bien et dans lequel chacun est responsable, il n'est pas nécessaire d'organiser plus de réunions que celles organisées.

### Avez-vous eu l'occasion d'organiser parfois des Daily Scrum Meetings ? Alternatives ?

Le premier Daily Scrum Meeting, du 30/11/2021, a permis de voir l'avancée de chacun sur les tâches qui leur étaient assignées, ainsi que de voir le travail restant à réaliser avant le prochain sprint.

<details><summary>Prise de notes de la réunion</summary>

```Alexandre```
* <u>Réalisé depuis la dernière réunion</u> : Documentation API sur le wiki
* <u>A faire d'ici la prochaine réunion</u> : /
* <u>Problème(s) rencontré(s)</u> : /

```Aurélien ```
* <u>Réalisé depuis la dernière réunion</u> : /
* <u>A faire d'ici la prochaine réunion</u> : RSE, corriger l'ajout d'un utilisateur + les photos des utilisateurs, prendre en compte les commentaires de Madame Vroman lors de la présentation du Sprint 3 par Teams
* <u>Problème(s) rencontré(s)</u> : récupérer les id des clients pour changer le nom des photos qu'on upload

```Cécile```
* <u>Réalisé depuis la dernière réunion</u> : Rajouté RGPD sur le site, avec une jolie page, début de sa US perso
* <u>A faire d'ici la prochaine réunion</u> : merge RGPD, finir la US perso et la mettre dans la page adéquate, faire RSE
* <u>Problème(s) rencontré(s)</u> : /

```Clémentine```
* <u>Réalisé depuis la dernière réunion</u> : Correction schéma réseau, pouvoir trier les grades comme on le souhaite sur la page
* <u>A faire d'ici la prochaine réunion</u> : Création page DevOps, vidéo de présentation
* <u>Problème(s) rencontré(s)</u> : /

```Corentin``` 
* <u>Réalisé depuis la dernière réunion</u> : IS perso bientôt finie, manque quelques détails au niveau du CSS
* <u>A faire d'ici la prochaine réunion</u> : terminer US perso, vérifier ds le trello, remettre à jour le dossier backend sur le wiki
* <u>Problème(s) rencontré(s)</u> : peut être besoin d'aide CSS/Bootstrap

```Ikram```
* <u>Réalisé depuis la dernière réunion</u> : correction du réseau (mise de la DB hors de la dmz), mise en place de spinner quand les pages chargent
* <u>A faire d'ici la prochaine réunion</u> : rangement + schéma + ... aller voir trello
* <u>Problème(s) rencontré(s)</u> : /

```Julie```
* <u>Réalisé depuis la dernière réunion</u> : commencé US perso, commencé présentation déontologie/rse 
* <u>A faire d'ici la prochaine réunion</u> : finir la US perso, finir présentation RSE, compléter certains points sur le wiki - corriger
* <u>Problème(s) rencontré(s)</u> : /

Sujet amené sur lors de la réunion
Problème : il faudrait pouvoir télécharger les photos du Raspberry vers le VPS (car quand il prend une photo cst mis dans le Raspberry, mais donc le VPS n'a pas accès au Raspberry pour récupérer ces photos pour les afficher sur le site).
Solution : les photos se prennent déjà depuis le VPS et s'enregistrent là --> à vérifier et à tester.


Problème : faut-il mettre des cookies ? car ce n'est pas un site vitrine du coup pas besoin de cookie ?
Solution : pas de cookie

***

</details>

Le second Daily Scrum Meeting, du 8/12/2021, a également permis de voir l'avancée de chacun sur les différentes tâches, et de pouvoir donc décider les éléments à montrer lors du coaching.

<details><summary>Prise de notes de la réunion</summary>

```Alexandre```
* <u>Réalisé depuis la dernière réunion</u> : documentation (api, page testing unitaires) + implémenter US 39 (pouvoir supprimer des photos enregistrées) - pratiquement finie
* <u>Problème(s) rencontré(s)</u>: /

```Aurélien```
* <u>Réalisé depuis la dernière réunion</u>: refait css de la page membres elle est responsive elle est finie, fin rse, résumé du sprint review 4
* <u>Problème(s) rencontré(s)</u>: bouton radio, il ne sait pas le dé-selectionner

```Cécile```
* <u>Réalisé depuis la dernière réunion</u>: fin rse, merger GDPR et WAF, résolution des bugs de son côté
* <u>Problème(s) rencontré(s)</u>: bloquer avec le modal au niveau des caméras

```Clémentine```
* <u>Réalisé depuis la dernière réunion</u>: page grade pouvoir trier les grades par ordre de priorité, + pouvoir supprimer des grades
* <u>Problème(s) rencontré(s)</u> : /

```Corentin```
* <u>Réalisé depuis la dernière réunion</u>: us perso (afficher les photos enregistrées dans une page) terminée et merge, refait la barre de navigation en responsive au niveau du design et du style, aider à droite à gauche des gens
* <u>Problème(s) rencontré(s)</u>: sur prendre les photos : ça marche en local mais pas sur le Raspberry

```Ikram```
* <u>Réalisé depuis la dernière réunion</u>: schéma réseau, implémentation de la DB au niveau VPS, début chiffrement pour le dossier des photos et arranger les photos pour la capture des photos sur le VPS
* <u>Problème(s) rencontré(s)</u>: /

```Julie```
* <u>Réalisé depuis la dernière réunion</u>: avancé sur us perso (notification qd qqun a le mauvais grade et qu'il veut rentré), rse fin
* <u>Problème(s) rencontré(s)</u> : /
* question : pour l'instant la reconnaissance se fait sur base des photos en local, donc est ce que le site fonctionne, comment est-ce qu'elle peut tester sa US personnelle pour l'instant
* réponse : simuler l'accès de la personne avec un bouton pour l'instant	

> Tâches à se diviser lors du Sprint Retrospective : mettre en lien les grades refusées et les photos car il faut que la caméra refuse qqun même si il la reconnait - repenser l'US de julie car soucis pour l'instant tous les bons liens ne sont pas faites - gérer les erreurs dans tout le backend-  harmoniser > le site - corriger 2-3 éléments sur navbar.

> A montrer lors de la démonstration : Aurélien - Sprint Review du sprint 4, Corentin - la page des photos

--> Aurélien et Alexandre suivront la présentation depuis discord

</details>

## Sprint Review - _Alexandre Derwa_ :
### Comment s'est passé la démo
### Impact sur le projet et avis du client


## Sprint Retrospective - _Cécile Bonnet_ :
### Introduction
Lors de ce sprint final, nous nous sommes plus concentré sur des tâches techniques que sur la programmation. De ce fait, il n'y a pas beaucoup de contenu à montrer. Nous avons eu une réunion avec le client et nous avons commencé à appliquer ses remarques.

### Point positifs et négatifs
🟢 Comme lors des sprints précédents, l'entente, la communication et l'entraide à été très bonne au sein du groupe.  
🟢 Nous avons continué le pair programming qui nous soulage de la tâche de review des US et qui nous permet d'avancer plus vite que si nous étions seul.  
🔴 Nous devrions essayer de moins laisser trainer les tâches afin de ne pas avoir des branches trop vieilles qui provoques des erreurs lors du merge.   

### Points à améliorer
❗ Nous nous rendons compte en approchant de la fin de notre projet que nous aurions dû passer plus de temps à définir des critère en début de projet tel que les couleurs, les polices.. 
De la même manière, définir des components tels que les boutons auraient permis de gagner du temps en réutilisant à chaque fois le même ainsi que d'avoir une harmonie d'une page à l'autre. 

### Conclusion
En conclusion, nous terminons le dernier sprint en étant satisfait du travail accomplis et en ayant réalisé la casi totalité des tâches que nous souhaitions effectuer. 
