Scrum Master du Sprint : *Aurélien Brille*

## Sprint Planning Meeting - _Clémentine Sacré_ : 

### US choisies & heures totales
1. En tant qu’utilisateur je souhaite pouvoir connecter la/les caméra(s) au Raspberry afin d'avoir accès au système de reconnaissance faciale. <br>
```Durée : 2h```
2. En tant qu'utilisateur je souhaite pouvoir connecter le Raspberry au réseau privé afin d'avoir une connexion sécurisée. <br>
```Durée : 1h```
3. En tant qu’utilisateur, je veux que la caméra me reconnaisse instantanément afin de déverrouiller la porte. <br>
```Durée : 40h```
4. En tant qu’utilisateur, je souhaite pouvoir ajouter/créer des utilisateurs via une caméra afin de leur permettre de déverrouiller la porte. <br>
```Durée : 10h```
5. En tant qu'utilisateur, je souhaite pouvoir créer des grades afin de donner des droits à certains utilisateurs pour certaines portes. <br>
```Durée : 5h```
6. En tant qu’utilisateur, je souhaite avoir une interface web afin de pouvoir gérer les caméras/utilisateur facilement. <br>
```Durée : 10h```

<br>
[[TOTAL|]] = 68h

<h6>Les descriptions des différentes US sélectionnées peuvent être retrouvées sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/User-Stories]].</h6>

### Aspects intéressants du déroulement

Le but de ce sprint est de lancer la base du projet et d'établir les éléments principaux du produit.<br>
La reconnaissance faciale va être mise en place, élément central de notre projet.<br>
La caméra contenant la reconnaissance faciale va être liée au Raspberry, ce qui va permettre de directement travailler sur le Raspberry, dès le début du projet.<br>
En parallèle, les éléments principaux du site web seront implémentés, comme la page page permettant de créer des membres, ainsi qu'une page grades qui permet de préciser les autorisations d'un utilisateur face à une caméra, et enfin une page permettant de voir les différentes caméras à distance (à ce niveau ce n'est que du frontend, il faudra ensuite lié ce frontend à la caméra et interagir entre les deux). <br>
Nous risquons donc d'avoir plus d'US pour les autres sprints, mais ce premier sprint est capital pour lancer la base du projet, étant donné qu'il va permettre de lancer la plupart de nos piliers dès le début (application web, infrastructure réseau, électronique), et donc de s'occuper de toute la partie installation - formations pratiquement uniquement au début de notre projet, et de pouvoir donc poser nos questions dès le début pour pouvoir rebondir suffisamment tôt en cas de problème.


## Daily Scrum Meeting - _Aurélien Brille_ : 

### Comment avez-vous communiqué entre vous durant le sprint ? Quand ? Qui ? Pour le Daily Scrum et en dehors .

Nous avons principalement communiqué en ligne. Nous avons utilisé Messenger et Discord pour organiser nos réunions et planifier les deux semaines du sprint a venir. Pour le travail en équipe sur Discord, nous avions un groupe pour le frontend/backend de l'application web (composé de Cécile, Clémentine et Aurélien) et un second groupe pour l'électronique/backend (composé de Corentin, Alexandre, Ikram et Julie). En plus de cette organisation en ligne, nous avions une réunion en présentiel tous ensemble le jeudi matin. Le premier jeudi à servi à déterminer les objectifs du sprint. Le 2e a servi de Daily Scrum et de mise au point pour tout le groupe et le 3e à servi de présentation du sprint.
À part pour le Daily Scrum, nous n'avions pas de dates fixes quand à nos réunions de travail, nous les organisions en général plusieurs jours à l'avance, en fonction du besoin et des disponibilités surtout.

### Avez-vous eu l'occasion d'Organiser parfois des Daily Scrum Meetings ? Alternatives ?

Nous n'avons pas pu réaliser un Daily Scrum Meeting quotidien par manque de disponibilité de chacun. Le Scrum Master à donc décider de réaliser 3 "Daily" Scrum par semaine ;

1. Le dimanche à 18h en live avec Ikram, Corentin, Alexandre et Aurélien (Scrum Master)
1. Le mardi après midi en live avec Clémentine, Julie, Cécile et Aurélien (Scrum Master)
1. Le jeudi matin avec l'ensemble du groupe en présentiel à l'EPHEC

Cette Alternative à permis au Scrum Master d'avoir une vue d'ensemble des deux groupes séparément ainsi que leur état d'avancement afin de présenter un topo global lors du jeudi avec tout le groupe réuni et de discuter des problèmes si besoin. 
Le Daily Scrum du dimanche et du mardi prenait en moyenne 12 minutes et celui du jeudi environ 20 minutes.
En conclusion, le Daily Scrum à démontrer que chacun savait son rôle et son objectif pour la fin du sprint, l'équipe avançait très bien par elle-même et une cohésion d'équipe était bien présente.



## Sprint Review - _Ikram Jaujate_ :

### Comment s'est passé la démo

La démonstration s'est bien déroulée. Nous avons pu montrer les différents US qui ont été réalisés dans ce premier sprint. 
La ```reconnaissance facial``` est entièrement fonctionnelle et certaines des pages comme ```Grades```, ```Cameras``` et la ```barre de navigation``` fonctionnent également. Ensuite, quelques questions et conseils des enseignants nous ont permis de fixer certaines priorités et de modifier des éléments du projet qui n'étaient pas clairs ou simplement inutiles.

En plus de cela, nous avons pu montrer au client l'avancement de notre projet.


### Impact sur le projet et avis du client
Le client est tout à fait satisfait de la démonstration du projet.
Mais il a également réalisé quelques remarques et conseils dont nous tiendrons compte.
<br/>
Les voici :<br/>


❓Peut on mettre un delay sur le temps de reconnaissance plutôt que sur la réouverture de la porte ? <br/>
❓  La porte est elle automatiquement refermée (=> verrouillage de la porte automatique) ou  elle se déverrouille une fois et reste ouverte ? 
<br/>
⚠️ !! Attention pas de DB sur le raspberry !! Le déployer sur un vps plutôt !!
<br/>
❓ Comment gère-t-on  une société qui est implémentée dans deux endroits différents ? <br/>
❓ Comment fait on pour que les employées puissent entrer dans les deux sociétés ? <br/>
❓ Que fait on de la base de donnée ? Où stocke-t-on les images de reconnaissances faciale ?<br/>
❓ Penser à une solution one drive ?<br/>
❓ Penser à bien détailler dans le cdc les options possibles du projet dans d’autres domaines. <br/>
❓Faire une infrastructure réseau avec plusieurs raspberry ? <br/>
❓ Grades : Ne peut on pas faire un grade par pièce et non pas par rand dans la compagnie ? Ne peut on pas dans les grades par rangs ajouter des pièces manuellement ? 
<br/>

## Sprint Retrospective - _Julie Fino_ :

Dans son ensemble, le premier sprint s'est très bien passé, beaucoup de travail a été fourni de la part des différents membres de l'équipe. La grande majorité des US/TT prévues pour ce sprint ont été réalisées et terminées. Durant ce sprint nous avons réalisé quelques Daily Scrum Meeting qui nous ont permis de voir l'avancement du projet. 
 
Nous sommes fières des résultats obtenus après le premier sprint et cela nous motive d'autant plus à nous investir dans ce projet. 
 
Nous nous sommes également rendu compte qu'il était mieux de ne pas être trop de personnes à s'investir sur la même US car ????
 
Quant à l'organisation du groupe, nous utilisons les outils tels que Trello, Clockify ainsi que Discord, ces outils nous permettent d'avoir une vision globale sur l'avancement du projet (voir quelles tâches sont en train d'être réalisées, quand programmer des réunions clients, ...). 

### Comment le sprint s'est-il déroulé ? ok

### Qu'est-ce qui s'est bien passé ? 

### Qu'est-ce qui devrait être changé ? Comment faire pour le changer ?

### Que pensez-vous ...

#### Des résultats obtenus ? ok

#### De l'efficacité de l'équipe ? Des relations dans l'équipe ?

#### De vos méthodes de travail ? Des outils que vous utilisez ? ok 

#### De ce que vous pourriez faire pour améliorer votre productivité ?