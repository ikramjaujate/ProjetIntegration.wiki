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

Nous discutons pratiquement tous les jours du projet, généralement par petit groupe étant sur une même tâche. Malgré tout, la quantité de travail diminuant ces dernières semaines, les communications se font plus rares. 

### Qui ?

Tout le monde participe aux discussions, quelle que soit la plateforme.

### Avez-vous eu l'occasion d'organiser parfois des Daily Scrum Meetings ? Alternatives ?

Nous avons réussi à nous voir à raison de une fois par semaine afin de réaliser un Daily Scrum Meeting, ce qui fait 2 réunions au cours du Sprint 5, s'étalant sur les 2 semaines. Cela n'aurait servi à rien de se voir plus, étant donné que c'est la fin de l'année, chacun d'entre nous est occupé avec d'autres cours, la quantité de travail a donc diminué pour ce sprint. <br>
Nous avons également pu réaliser une réunion intermédiaire en présentiel, après notre coaching du jeudi, afin de clarifier certains points et certaines questions en suspens.


Le premier Daily Scrum Meeting, du **30/11/2021**, a permis de voir l'avancée de chacun sur les tâches qui nous étaient assignées, ainsi que de voir le travail restant à réaliser avant le prochain sprint.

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
* <u>Réalisé depuis la dernière réunion</u> : US perso bientôt finie, manque quelques détails au niveau du CSS
* <u>A faire d'ici la prochaine réunion</u> : Terminer US perso, vérifier ds le trello, remettre à jour le dossier backend sur le wiki
* <u>Problème(s) rencontré(s)</u> : peut être besoin d'aide CSS/Bootstrap

```Ikram```
* <u>Réalisé depuis la dernière réunion</u> : Correction du réseau (mise de la DB hors de la dmz), mise en place de spinner quand les pages chargent
* <u>A faire d'ici la prochaine réunion</u> : Rangement backend + schéma réseau
* <u>Problème(s) rencontré(s)</u> : /

```Julie```
* <u>Réalisé depuis la dernière réunion</u> : A commencé US perso, commencé présentation déontologie/rse 
* <u>A faire d'ici la prochaine réunion</u> : Finir la US perso, finir présentation RSE, compléter certains points sur le wiki - corriger
* <u>Problème(s) rencontré(s)</u> : /

Sujet(s) amené(s) sur lors de la réunion : <br>
**Problème** : il faudrait pouvoir télécharger les photos du Raspberry vers le VPS (car quand il prend une photo cst mis dans le Raspberry, mais donc le VPS n'a pas accès au Raspberry pour récupérer ces photos pour les afficher sur le site). <br>
**Solution** : les photos se prennent déjà depuis le VPS et s'enregistrent là --> à vérifier et à tester.

**Problème** : Faut-il mettre des cookies ? car ce n'est pas un site vitrine du coup pas besoin de cookie ? <br>
**Solution** : Pas mettre de cookie

</details>

***

Le second Daily Scrum Meeting, du **8/12/2021**, a également permis de voir l'avancée de chacun sur les différentes tâches, et de pouvoir donc décider les éléments à montrer lors du coaching.

<details><summary>Prise de notes de la réunion</summary>

```Alexandre```
* <u>Réalisé depuis la dernière réunion</u> : Documentation (api, page testing unitaires) + implémenter US 39 (pouvoir supprimer des photos enregistrées) - pratiquement finie
* <u>Problème(s) rencontré(s)</u>: /

```Aurélien```
* <u>Réalisé depuis la dernière réunion</u>: Refait css de la page membres elle est responsive elle est finie, fin rse, résumé du sprint review 4
* <u>Problème(s) rencontré(s)</u>: Bouton radio, il ne sait pas le dé-selectionner

```Cécile```
* <u>Réalisé depuis la dernière réunion</u>: Fin rse, merger GDPR et WAF, résolution des bugs de son côté
* <u>Problème(s) rencontré(s)</u>: Bloquée avec le modal au niveau des caméras

```Clémentine```
* <u>Réalisé depuis la dernière réunion</u>: Page grade pouvoir trier les grades par ordre de priorité, + pouvoir supprimer des grades
* <u>Problème(s) rencontré(s)</u> : /

```Corentin```
* <u>Réalisé depuis la dernière réunion</u>: US perso (afficher les photos enregistrées dans une page) terminée et merge, refait la barre de navigation en responsive au niveau du design et du style, aider à droite à gauche des gens
* <u>Problème(s) rencontré(s)</u>: Pour prendre les photos : ça marche en local mais pas sur le Raspberry

```Ikram```
* <u>Réalisé depuis la dernière réunion</u>: Schéma réseau, implémentation de la DB au niveau VPS, début chiffrement pour le dossier des photos et arranger les photos pour la capture des photos sur le VPS
* <u>Problème(s) rencontré(s)</u>: /

```Julie```
* <u>Réalisé depuis la dernière réunion</u>: Avancé sur US perso (notification qd qqun a le mauvais grade et qu'il veut rentré), rse fin
* <u>Problème(s) rencontré(s)</u> : /
* **Question** : Pour l'instant la reconnaissance se fait sur base des photos en local, donc est ce que le site fonctionne, comment est-ce qu'elle peut tester sa US personnelle pour l'instant
* **Solution** : Simuler l'accès de la personne avec un bouton pour l'instant	

> Tâches à se diviser lors du Sprint Retrospective : mettre en lien les grades refusées et les photos car il faut que la caméra refuse qqun même si il la reconnait - repenser l'US de julie car soucis pour l'instant tous les bons liens ne sont pas faites - gérer les erreurs dans tout le backend-  harmoniser > le site - corriger 2-3 éléments sur navbar.

> A montrer lors de la démonstration : Aurélien - Sprint Review du sprint 4, Corentin - la page des photos

--> Aurélien et Alexandre suivront la présentation depuis discord

</details>

***

## Sprint Review - _Alexandre Derwa_ :
### Comment s'est passé la démo

Dans l'ensemble la démonstration s'est bien passée, il restait que quelques petits détails à peaufiné pour finaliser le projet. 
Le gros point à présenter était la page galerie qui regroupe les photos prise sur les caméras. 
Nous avons pris en compte ces remarques pour finir le projet comme il faut.
Nous avons eu quelques remarques sur quelques détails voici un résumé : 

👉🏼 US 34 : En tant qu’utilisateur, je souhaite pouvoir retrouver l’ensemble de mes photos enregistrées dans un endroit approprié afin de choisir si je garde celles-ci ou non. <br>
Remarques : 
- si on veut en garder, il est mieux de la télécharger <br>
- GDPR : pourquoi on a exporter la photo ? car plus en règle avec le GDPR -> on a besoin de le documenter et inisiter sur la responsabilité de l'utilisateur(demander double confirmation)

👉🏼 Chiffrement du dossier contenant les photos 

👉🏼 LE port 5430 : le port est filtré alors qu'il n'est pas exposé. Si il n'est pas exposé on ne peut pas le voir 
-> il faut l'exposé pour le voir

👉🏼 le type de vpn : caméra connectée au pc comme ça mais réfléchir au type de vpn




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
