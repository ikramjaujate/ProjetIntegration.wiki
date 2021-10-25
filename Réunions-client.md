## Première réunion : 22/09/2021

Durant cette première réunion avec notre client Martin Michotte, nous avons pu discuter du projet en général pour faire le point sur ce qu'il souhaite obtenir au terme de ce projet.
 
Nous avons également déterminé la fréquence de nos réunions qui se ferait idéalement toutes les deux semaines.

## Deuxième réunion : 10/10/2021

Durant cette réunion, nous avons présenté l'avancement général du projet :

* Démonstration de la reconnaissance faciale ainsi que le déverrouillage 
* Démonstration de l'application web (page des grades, page de création profil utilisateur, page récupérant le flux de la caméra)

Suite à cela, des problèmes ont été soulevés : 

* Lors du déverrouillage de la porte, peut-on mettre un delay sur le temps de reconnaissance plutôt que sur la réouverture de la porte ? 
* La porte est elle automatiquement refermée (=> verrouillage de la porte automatique) ou se déverrouille-t-elle une fois et reste ouverte ? 
!! Attention pas de DB sur le raspberry !! Le déployer sur un vps plutôt !!
* Comment gère-t-on  une société qui est implémentée dans deux endroits différents ? Comment fait-on pour que les employées puissent entrer dans les deux sociétés ? Que fait on de la base de données ? Où stocke-t-on les images de reconnaissances faciale ?
* Penser à une solution one drive ?
* Penser à bien détailler dans le cdc les options possibles du projet dans d’autres domaines. 
* Faire une infrastructure réseau avec plusieurs raspberry ? 
* Dans la page grade, peut on pas faire un grade par pièce et non pas par rand dans la compagnie ? Ne peut on pas dans les grades par rangs ajouter des pièces manuellement ? (Mixte des deux propositions)
Les notes que j'ai pris pendant la réunion client


## Troisième réunion : 24/10/2021

Durant ce rendez-vous client, nous avons présenté l'avancement du projet réalisé lors du sprint 2 : 

* L'activation / désactivation de la caméra (quand elle est désactivée il n'y a aucun flux de données).
* L'avancement de la page d'accueil de l'application web ainsi que les modifications à apporter suites aux remarques du sprint 2.
* La page des grades avec la sélection des caméras et notifications.

Le client nous a fait plusieurs remarques concernant le projet : 
 
* Les icônes de la barre de navigation sont trop grands.
* On retrouve 2 styles différents de bordures sur la page d'accueil, cela n'est pas très esthétique.
* Il est mieux d'éviter de cliquer sur la page d’accueil pour les états, les voir directement .
* Afficher dans quelle onglet dans la barre de navigation on se trouve.
* Pouvoir rechercher une camera lorsqu’on veut modifier son état dans les grades.
* Pouvoir trier l’ordre des caméras lorsqu’on veut les modifier (selon leur nom, leur état, leur notification, intéressant de proposer le tri lorsqu’on propose des listes). 
* Tout activer et désactiver lors de la modification des grades.
* _Conseil_ : standardiser les images pour chacune des images (le format, compresser) pour que chacune des caméras puisse les lire (+ Green IT pour la compression).
* _Conseil_ : exporter les images depuis un serveur (AmazonS3) c’est plus propre que les images en local (on peut partir là dessus au début, mais faudra peut être modifier). 
* Revoir le système de reconnaissance qui charge TOUTES les photos dès le début, ça risque de prendre bcp de ressources.
* _Conseil_ : lancer le déploiement le plus rapidement possible (avoir le temps de gérer le backend-frontend parce que ça va être être différent depuis un VPS).
* _Conseil_ : faire du lintage (linter) et automatiser ce linter, histoire qu’il corrige tout lui même automatiquement des qu’on push dans GitHub et qui permettent de faire un rapport sur ce qu’il s’est passé au niveau du code.
* _Conseil_ : ne pas push les données privés (.env) et ne pas partager les mots de passe.
