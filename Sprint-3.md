Scrum Master du Sprint : *Alexandre Derwa*

## Sprint Planning Meeting - _Julie Fino_

### Liste des US 

<details>
 
10.En tant qu’utilisateur, je souhaite recevoir des photos des personnes se trouvant devant la caméra afin de savoir qui essaye de rentrer dans l'établissement.<br>
```Durée : 4H30 ```
 
11.En tant qu’utilisateur, je souhaite connaître rapidement l’état de ma caméra à distance afin de savoir si elle est fonctionnelle.<br>
```Durée : 3H```

14.En tant qu’utilisateur, je souhaite être informé lorsque ma caméra s’éteint afin de pouvoir la réactiver.<br>
```Durée : 3H```

17.En tant qu'utilisateur, je souhaite pouvoir choisir la caméra à voir en live afin de voir ce qu'il se passe devant l'entrée.<br>
```Durée : 2H ```

19.En tant qu’utilisateur, je souhaite que ma caméra s’allume lorsqu’il y a un mouvement devant elle afin de reconnaitre les éventuelles personnes qui souhaiteraient rentrer.<br>
```Durée : 5H```

20.En tant qu’utilisateur, je souhaite pouvoir m’identifier afin d’accéder à mes données personnelles.<br>
```Durée : 10H```

21.En tant qu’utilisateur, je souhaite avoir un indicateur après ma reconnaissance faciale afin de savoir si l’opération est un succès ou non.<br>
```Durée : 2H```

22.En tant qu'utilisateur je souhaite avoir un indicateur représentant la connexion de ma caméra afin de m'assurer qu’elle soit prête à fonctionner.<br>
```Durée : 2H```

24.En tant qu'utilisateur, je souhaite pouvoir créer des utilisateurs afin qu'ils puissent avoir accès ou non à l'établissement.<br>
```Durée : 5H```

26.En tant qu'utilisateur, je souhaite pouvoir modifier et/ou supprimer les données d’un utilisateur.<br>
```Durée : 5H```

27.En tant qu’utilisateur, je souhaite pouvoir utiliser l’application sur différentes plateformes afin de pouvoir utiliser l'application partout où je suis.<br>
```Durée : 25H```

30.En tant qu’utilisateur, je souhaite pouvoir gérer mes données personnelles afin de modifier celles-ci ou non.<br>
```Durée : 5H```

32.En tant qu’utilisateur, je souhaite pouvoir télécharger des vidéos et des photos dans ma galerie personnelle afin de garder une trace indéfiniment localement.<br>
```Durée : 1H```

33.En tant qu’utilisateur, je souhaite pouvoir retrouver l’ensemble des vidéos qui contiennent un mouvement détecté dans un endroit spécifique afin de garder une trace sur mon compte.<br>
```Durée : 6H```
</details>

```Durée totale : 78H30```

### Aspects intéressants du déroulement
Durant ce sprint, nous allons également commencer la réalisation des tests unitaires et de la mise en place d'un linter. 
Nous avons prévu plus de tâches/US pour ce sprint-ci car celui-ci dure 3 semaines.

## Daily Scrum Meeting - *Alexandre Derwa* : 

### Comment avez-vous communiqué entre vous durant le sprint ? Quand ? Qui ? Pour le Daily Scrum et en dehors .
La plupart du temps nous utilisons des outils de communication en ligne tel que messenger et discord pour communiquer durant le sprint. C'est sur ces moyens de communications que toute l'organisation se met en place pour les appels vidéos et autres. 

_Quand ?_

Un peu tout les jours, lorsque quelqu'un à une question il le met dans le groupe. 

_Qui ?_

Tout le groupe discute sur la conversation de groupe messenger et le serveur discord. C'est aussi grâce à cela que nous arrivons à établir un certain rythme de travail

_Daily scrum ?_


Lorsqu'il faut organiser un Daily scrum, il me suffisait d'envoyer un message sur le groupe messenger pour organiser un jour et une heure de rendez-vous pour un appel vidéo. Ensuite toute les informations s'échangaient lors de la discussion vidéo via le serveur discord.
Et lorsque nous avions l'occasion et la nécessité , nous discutions après les cours en présentiel ou lors des temps de midi. Cela est bien plus efficace pour organiser des discussions structurées et dynamique.


### Avez-vous eu l'occasion d'Organiser parfois des Daily Scrum Meetings ? Alternatives ?

Oui j'ai pu organiser un Daily scrum meeting lors du sprint. Celui ci visait à remarquer l'avancement de chacun afin de faire des correction sur notre organisation. C'est à dire que si quelqu'un était en retard sur une US, une autre personne du groupe étant déjà avancé pouvait aider l'autre personne. Ainsi grâce au Daily Scrum meeting nous avons pu voir une vue d'ensemble sur l'avancement du sprint et sur les taches réalisés par chacun.



## Sprint Review - *Corentin Dallenogare* :
### Comment s'est passé la démonstration ? 
Dans l'ensemble, la démonstration s'est bien passée. Quelques petites remarques vont nous aider à améliorer l'expérience utilisateur.

👉🏼 **US 21 : Démonstration des leds** : Corentin a montré que lorsque la caméra de la webcam le reconnait, la led verte s'allume. Dans le cas contraire, la led rouge s'allume.  
_Remarques_ :  _Pas de remarques_

👉🏼 **US10 recevoir des photos des personnes** :  Il est possible de prendre des photo des personnes présentent devant la porte via un bouton
_Remarques_ : 

👉🏼 **US11 connaître rapidement l’état de ma caméra** :  Il est possible de visionner ses caméra à distance
_Remarques_ : 
> pourquoi utiliser cam2 comme url?
> Donner un titre à la page
> Potentiellement donner une description de page, si nécessaire
> Mettre des boutons visible afin d'accéder aux fonctionnalités
> Ajouter une barre pour scroller
> Réfléchir à l'option de recherche. Est elle plus importante que l'option de tri?

👉🏼 **US 4 ajouter/créer des utilisateurs** :    Il est possible d'ajouter des utilisateurs directement via la page web. Nous pouvons spécifier le grade et les photos 
_Remarque_ :  
> Il vaut mieux qu'un seul bouton pour envoyer les photo et le formulaire
> On envoie formulaire via l'url, il est recommandé de le faire via le body
> Définir le nom de la page
> Mettre plutôt un logo 'poubelle' pour la suppression d'une personne
> Que se passe t'il si nous avons 2 personnes avec le même nom et prénom?
 

### Impact sur le projet et avis du client  
  
  
  
**Page Utilisateurs** :     
  
📍   Modification du logo de suppression
📍   Réflexion si nous avons  2 personnes avec le même nom et prénom
  
**Home** :  
      
📍   La page regroupe maintenant toutes les caméras
📍   Futur ajout d'option de recherche



**Notes générales** :   
   
📍   Il faut penser à mettre toutes les parties ensemble (raspberry + application web)
📍   Il faut bien sécuriser le backend pour éviter les problèmes
📍   Bien sécuriser les routes


## Sprint Retrospective - _Aurélien Brille_

Pour ce 3e sprint nous avons eu une semaine de plus pour le réaliser, ce qui à permis à tous de prendre plus de temps pour réaliser les choses qui nous étaient attribuées et de rattraper certains retards.

### Points positifs et négatifs ;

🟢 Nous avons donc eu plus de temps pour aider les autres lorsque quelque chose n'allait pas car en 3 semaines (dont une de "congé") nous avons pu répartir mieux la travail pour ce sprint.


🟢 L'esprit d'équipe était fort présent. Nous avons passé beaucoup de temps sur Discord en petit groupe, ou plus grand, pour permettre d'avancer et finaliser toutes les tâches du sprint 3 et celles non-finies des sprints précédent.


🟢 Nous avons également pu prendre un peu de repos grâce à cette semaine, nous permettant d'être plus en forme et motivé pour la suite. Également pour prendre du recul sur le projet et voir ce qu'il nous manquait à faire ou ce qui n'allait pas.

🔴 Quelques soucis sur les merges persistaient encore (bien que moins important) mais nous avons eu quelques problèmes pour certains.


🔴 Vu que nous avions une semaine de vacances, il était plus difficile de trouver des dates pour travailler en groupe car personne n'était jamais disponible tous ensemble pour réaliser telle ou telle tâche. Le travail fourni pendant cette période à surement un peu été ralenti. Cela n'empêche que tout à été réalisé en temps et en heure.

### À améliorer ;

* La planification de nos rendez-vous : il est arrivé assez souvent d'avoir des problèmes de réunion de groupe.

### Conclusion

En conclusion ce sprint s'est très bien déroulé, tout le monde se rend bien compte que le projet avance vite et chacun arrive à garder le rythme. De manière générale le groupe est très à l'écoute de chacun, tout le monde se parle et discute de ses problèmes. Les remarques des professeurs ont bien été écoutées en appliquées.
À nous de continuer dans cette optique jusqu'à la fin du projet

