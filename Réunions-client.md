## Réunions

* [[Première réunion|https://github.com/ikramjaujate/ProjetIntegration/wiki/R%C3%A9unions-client#premi%C3%A8re-r%C3%A9union--22092021]] - 22/09/2021
* [[Deuxième réunion|https://github.com/ikramjaujate/ProjetIntegration/wiki/R%C3%A9unions-client#deuxi%C3%A8me-r%C3%A9union--10102021]] - 10/10/2021
* [[Troisième réunion|https://github.com/ikramjaujate/ProjetIntegration/wiki/R%C3%A9unions-client#troisi%C3%A8me-r%C3%A9union--24102021]] - 24/10/2021
* [[Quatrième réunion|https://github.com/ikramjaujate/ProjetIntegration/wiki/R%C3%A9unions-client#quatri%C3%A8me-r%C3%A9union--15112021]] - 15/11/2021
* [[Cinquième réunion|https://github.com/ikramjaujate/ProjetIntegration/wiki/R%C3%A9unions-client#cinqui%C3%A8me-r%C3%A9union--06122021]] - 06/12/2021
* [[Sixième réunion|https://github.com/ikramjaujate/ProjetIntegration/wiki/R%C3%A9unions-client#sixi%C3%A8me-r%C3%A9union--122021]] - ?/12/2021
* [[Septième réunion|https://github.com/ikramjaujate/ProjetIntegration/wiki/R%C3%A9unions-client#septi%C3%A8me-r%C3%A9union--122021]] - ?/12/2021

## Première réunion : 22/09/2021

Durant cette première réunion avec notre client Martin Michotte, nous avons pu discuter du projet en général pour faire le point sur ce qu'il souhaite obtenir au terme de ce projet.
 
Nous avons également déterminé la fréquence de nos réunions qui se ferait idéalement toutes les deux semaines.

## Deuxième réunion : 10/10/2021

Durant cette réunion, nous avons présenté l'avancement général du projet, pour le ```Sprint 1``` :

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

Durant ce rendez-vous client, nous avons présenté l'avancement du projet réalisé lors du ```Sprint 2``` : 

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


## Quatrième réunion : 15/11/2021

Durant ce rendez-vous client, nous avons présenté l'avancement du projet réalisé lors du ```Sprint 3``` : 

* Le fait de pouvoir prendre en photo de la caméra en live et de pouvoir visionner cette photo depuis une notification
* Un retour de la reconnaissance faciale, via des LEDs (rouge : refusé/inconnu, vert : accepté)
* La page des membres
* La modification d'un membre
* Le déploiement du site

Le client nous a fait plusieurs remarques concernant le projet : 

📍 **Electronique**
* Le client trouve que c'est bien avec les LEDs

📍 **Page accueil/caméra**
* Mettre un titre à la page, les titres seraient intéressants pour savoir sur quelle page on est, et peut être même une description (à nous de voir si ce serait utile, voir si on sait quoi faire sans avoir de description, il faut que la page puisse être intuitive)
* Mettre des filtres sur les caméras (pour voir plus rapidement les caméras actives, ou inactives)
* Mettre une option de recherche (c'est plus importante que l'option de tri), dans le cas où on a beaucoup de caméra
* Mettre un petit œil ou quelque chose du style pour montrer qu’on peut cliquer sur chaque camera (ou un petite bulle - title - tooltip) ou un cursor pointer 
* Les lignes pour chaque caméras sont trop espacées
* Il manque la scrollbar, on sait pas qu’on peut scroller 
* Mettre une option recherche - tri sur les caméras

📍 **Barre de navigation**
* Mettre en avant dans la barre de navigation où on se trouve actuellement 

📍 **Page membre** 
* Mettre une barre de scroll 
* Changer le formulaire de la création de membre page membre 
* Permettre de chercher des membres sans faire attention à la casse (si mec s’appelle test, pour le retrouver en tapant TEST)
* Empêcher le fait d’avoir le même nom ET prénom que quelqu’un d’autre, pouvoir les différencier (via un noma par exemple, comme ça peut l’être dans les entreprises, un quadrigramme par exemple), il faudrait donc un identifiant unique
* Le bouton "Enregistrer" et le bouton "Envoyer" pour la création d’un membre ne sont pas clairs (le nom des boutons n'est pas clair), ne mettre qu’un seul bouton, qui charge les photos et envoie les infos direct page membre (--> 1 formulaire = 1 bouton d'envoi)
* Retirer l’API qui crée un utilisateur et qui se met dans l’url (fin pas perdre trop de temps dessus mais c'est bizarre, plus propre d'envoyer les paramètres via le body) 
* Nom de la route --> community ou member

📍 **Autre** 
* Les noms des routes sont bizarres, trouver des noms logiques et intuitifs (éviter cam2 par exemple)
* Créer des comptes différents pour gérer les différents droits que l’utilisateur peut avoir sur le site pages membres 
* Priorité : mettre la barre de navigation absolument sur la page principale et créer les routes 
* Priorité : bien sécuriser les routes (suite au login de l’utilisateur) au niveau du frontend et du backend
* Bien sécuriser le backend pour éviter les soucis
* Est ce que les parties ont déjà été mises ensemble? Il est temps de tout lier, de faire des liens entre les différentes fonctionnalités

## Cinquième réunion : 06/12/2021

Durant ce rendez-vous client, nous avons présenté l'avancement du projet réalisé lors du ```Sprint 4``` : 

* La maquette de notre porte, avec les LEDs et la porte qui coulisse
* La page login
* La page settings

Le client nous a fait plusieurs remarques concernant le projet : 

* Mettre une résistance entre la LED et le RaspBerry? (Pas très important; ce n'est pas le + prioritaire)
* Question du client : la manière donc la vidéo est mise en ligne est bizarre (redemander à Corentin)

📍 **Page settings** 
* Lors de la modification du mot de passe, il faudrait déconnecter tout le monde (ne pas se concentrer là dessus pour l'instant, pas le + important), mais surtout pas déconnecter la personne en cours
Pour pouvoir déconnecter les autres ordinateurs, il faudrait rendre le token actuel comme périmé quand on change de mot de passe. Le rendre invalide chez les autres. Le token se base sur le mot de passe lorsqu'on le crée
* Donc ne surtout pas déconnecter un user quand il modifie son mot de passe

📍 **Page membre** 
* Pouvoir afficher un identifiant unique pour chaque membre pour pouvoir les différencier directement sur la page membre (comme ça a avait déjà été dit lors d’une autre réunion), car là si il y en a plusieurs avec le même nom et prénom, on ne peut pas s'y retrouver
* On ne sait pas supprimer le membre si il existe 2 membres avec le même nom ; à revérifier certains membres ne peuvent pas se supprimer 
* Quand on ouvre 2 pages dans différents endroits, on peut supprimer un utilisateur et le modifier de l’autre côté sans que ça crash. On ne vérifie pas que l’utilisateur existe bien avant de le modifier. On ne teste pas si la requête renvoie bien un 200, on dit juste ok c’est modifié
* Corriger toutes les erreurs de React qui s’affichent dans la console
* Dans la route qui supprime un membre, ne pas retourner « message » : ok mais il faut retourner le nombre de colonne impactée et pas juste ok 
* Revoir les if error pour ne pas retourner des informations sensibles
* Retravailler le style (les formulaires dans la page membre, les barres de recherches sur la page membres, bouton ordre photo), essayer d’avoir un style commun sur le site. C’est très important d’avoir un bon site sans erreur qui n’a pas forcément encore de log mais qui est agréable à l'utilisation 

📍 **Page grades** 
* Enlever la scrollbar de la modification d'un grades 

📍 **Code**
* Pas faire des query dans des query, mais chaque query dans une fonction et appeler chacune des fonctions 
* Soucis : le site se recharge à chaque changement de page --> pas forcément normal
* Éviter de faire un import conditionnel dans le fichier App.js de tous les components. Avec ces import, ça importe toutes les pages d’un coup, c’est très lourd. Importer juste quand on a besoin, pas tout au début (= « faire du leasing »)

📍 **Autre** 
* Bien cadenacer le site dans son ensemble, il est trop détaché rien ne se ressemble il est temps de mettre des liens entre tout. Il aurait fallu choisir un thème des le début, des couleurs, des maquettes, des polices, … créer des dossiers partager où on se partage le boutons comme ça quelqu’un qui crée un bouton tout le monde devra utiliser le même, et ça uniformisera le style. Il faut « automatiser » le CSS pour éviter les différences
* Changer le port 22 par défaut 
* Très bien qu’on ne sache pas atteindre le port 5432 qu’en mettant l’IP du port (il n’est pas exposé)
* Ne pas filtrer le port 5432 alors qu’il n’est pas exposé, ça donne des indices sur le fait qu’on utilise le port 5432
* Supprimer le user Postgress ou limiter ses droits 
* S’entraîner à faire des choses en simultané pour vérifier notre site (roder notre backend)

[[Tâche principale à faire actuellement|]] : Arrêter de développer de nouvelle fonctionnalité et harmoniser, homogénéiser l’entièreté du site, supprimer les barres latérales scrollbar, réduire la police, faire en sorte qu’il n’y ai pas de bug

## Sixième réunion : ?/12/2021
```Sprint 5```

## Septième réunion : ?/12/2021
```Présentation finale```
