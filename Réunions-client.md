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