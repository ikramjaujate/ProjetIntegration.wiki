## Description de la technologie : 

Nous avons décidé d'utiliser Express comme module NodeJS car il est très pratique et assez facile d'utilisation puisque nous l'avons utiliser l'année passée.
Les API dépendent des routes et afin que l'utilisateur puisse accéder aux différentes pages du site web nous avons du créer des routes pour chaque page du site web.
Ci dessous vous pourrez retrouver la liste des différentes routes que nous avons défini dans le backend.

## Les routes du site web

| Description  | Chemin | Méthode | Réponse |
| ------------- | ------------- | ------------- | ------------- |
| Retourne l'HTML de la page acceuil pour tout chemin autre que les routes ci dessous ([*](https://github.com/ikramjaujate/ProjetIntegration/wiki/Description-de-l'API#si-lutilisateur-choisit-d%C3%A9crire-un-autre-chemin-que-les-3-routes-ci-dessus-dans-lurlgrade-cameras-membreet-quil-est-logg%C3%A9-sur-le-site-web-il-sera-automatiquement-redirig%C3%A9-vers-la-page-daccueil-httpsprojet4x4vertbehome)) | `/home` | GET | HTML de la page d'accueil |
| Retourne l'HTML de la page des [grades](https://github.com/ikramjaujate/ProjetIntegration/wiki/Description-de-l'API#-page-des-grades) | `/grade` | GET | HTML de la page |
| Retourne l'HTML de la page des [caméras](https://github.com/ikramjaujate/ProjetIntegration/wiki/Description-de-l'API#-page-des-cam%C3%A9ras) | `/cameras` | GET | HTML de la page  |
| Retourne l'HTML de la page des [membres](https://github.com/ikramjaujate/ProjetIntegration/wiki/Description-de-l'API#-page-des-membres) | `/members` | GET | HTML de la page |
| Retourne l'HTML de la page du [login](https://github.com/ikramjaujate/ProjetIntegration/wiki/Description-de-l'API#-page-du-login) si l'utilisateur n'est pas loggé ([**](https://github.com/ikramjaujate/ProjetIntegration/wiki/Description-de-l'API#si-lutilisateur-choisit-d%C3%A9crire-nimporte-quel-autre-chemin-dans-lurl-du-site-sans-%C3%AAtre-logg%C3%A9-au-siteweb-il-sera-automatiquement-redirig%C3%A9-vers-la-page-httpsprojet4x4vertbelogin)) | `/login` | GET | HTML de la page |
| Retourne l'HTML de la page de l'affiche des [photos](https://github.com/ikramjaujate/ProjetIntegration/wiki/Description-de-l'API#-page-des-photos) | `/photos` | GET | HTML de la page  |

### (*)Si l'utilisateur choisit d'écrire un autre chemin que les 3 routes ci dessus dans l'url("/grade", "/cameras", "/membre")et qu'il est loggé sur le site web, il sera automatiquement redirigé vers la page d'accueil "https://projet.4x4vert.be/home". 
### (**)Si l'utilisateur choisit d'écrire n'importe quel autre chemin dans l'url du site sans être loggé au siteweb, il sera automatiquement redirigé vers la page "[https://projet.4x4vert.be/login](https://projet.4x4vert.be/testingtheredirect)"


## Requètes API 

Nous avons réaliser des API's pour toutes sortes de fonctionnalitées, vous retrouverez toutes les API développées triée par page ci-dessous.

> ### ▶ Page des grades 
<table>
    <tr>
        <th>Description</th>
        <th>Méthode</th>
        <th>Chemin</th>
        <th>Input</th>
        <th>Output</th>
    </tr>
    <tr>
        <td>Récupère les informations des différents grades existants</td>
        <td>GET</td>
        <td>/grades</td>
        <td></td>
        <td>idGrade, nameGrade, color, allowedCamera, refusedCamera</td>
    </tr>
    <tr>
        <td>Récupère le nombre de membres appartenant à un certain grade</td>
        <td>GET</td>
        <td>/grades/members</td>
        <td></th>
        <td>idGrade, members</td>
    </tr>
    <tr>
        <td>Récupère les actions de chacune des caméras pour un grade donné</td>
        <td>GET</td>
        <td>/grades/:idGrade/cameras</td>
        <td>idGrade</td>
        <td>idAccess, idProfile, nameCamera, allowed, notification</td>
    </tr>
    <tr>
        <td>Crée un nouveau grade</td>
        <td>PUT</td>
        <td>/grades</td>
        <td>nameGrade, idColor</td>
        <td></td>
    </tr>
    <tr>
        <td>Récupère les différentes couleurs existantes pour la création/modification de grade</td>
        <td>GET</td>
        <td>/grades/colors</td>
        <td></td>
        <td>idColor, codeColor</td>
    </tr>
    <tr>
        <td>Modifie les actions et notifications des caméras pour un grade donné</td>
        <td>POST</td>
        <td>/grades/:idGrade/acces</td>
        <td>idGrade, actions, notifications</td>
        <td></td>
    </tr>
    <tr>
        <td>Sélectionne tous les grades avec leur ID correspondant</td>
        <td>GET</td>
        <td>/grades-infos</td>
        <td> IdGrade, nameGrade </td>
        <td></td>
    </tr>
<tr>
        <td>Modifie les actions d'une caméra pour un grade</td>
        <td>POST</td>
        <td>/grades/:idGrade/action</td>
        <td> IdGrade, action, camera</td>
        <td></td>
    </tr>
<tr>
        <td>Modifie les notification pour une caméra d'un grade</td>
        <td>POST</td>
        <td>/grades/:idGrade/notification</td>
        <td> IdGrade, notification , camera</td>
        <td></td>
</tr>
</table>






> ### ▶ Page des caméras

<table>
<tr>
        <th>Description</th>
        <th>Méthode</th>
        <th>Chemin</th>
        <th>Input</th>
        <th>Output</th>
    </tr>
<tr>
        <td>Récupère toutes les caméras et leurs état</td>
        <td>GET</td>
        <td>/cameras</td>
        <td> id_camera, name_camera, name_status </td>
        <td></td>
    </tr>
<tr>
        <td>Récupère les screenshot prit par l'utilisateur via l'application </td>
        <td>GET</td>
        <td>/pictureScreenshoot</td>
        <td></td>
        <td>Renvoie une liste des images du client</td>
    </tr>
</table>



> ### ▶ Page des membres

<table>
<tr>
        <th>Description</th>
        <th>Méthode</th>
        <th>Chemin</th>
        <th>Input</th>
        <th>Output</th>
    </tr>
<tr>
        <td>Ajoute un nouvel utilisateur dans la base de données</td>
        <td>PUT</td>
        <td>/client</td>
        <td> IdGrade, firstName, lastName </td>
        <td> STATUS CODE : 200</td>
    </tr>
<tr>
        <td>Récupère toutes les informations des membres présent dans la db</td>
        <td>GET</td>
        <td>/members</td>
        <td> id_member, id_grade, first_name, last_name, name_grade, name_color </td>
        <td></td>
    </tr>
<tr>
        <td>Permet de supprimer un membre via son ID</td>
        <td>DELETE</td>
        <td>/members/:idMember</td>
        <td>idMember</td>
        <td>STATUS CODE : 200</td>
    </tr>
<tr>
        <td>Retrouver les informations d'un membre via son ID</td>
        <td>GET</td>
        <td>/members/:idMember</td>
        <td>idMember</td>
        <td>id_member, id_grade, first_name, last_name, name_grade, name_color </td>
    </tr>
<tr>
        <td>Retrouver le nom et prenom d'un membre via son ID</td>
        <td>GET</td>
        <td>/membres/:idMember/name</td>
        <td>idMember</td>
        <td>first_name, last_name</td>
    </tr>
<tr>
        <td>Retrouver les photos d'un membre en particulier</td>
        <td>GET</td>
        <td>/membres/:idMember/photos</td>
        <td>idMember</td>
        <td>album of pictures</td>
    </tr>
<tr>
        <td>Compter le nombre de photos d'un membre</td>
        <td>GET</td>
        <td>/membres/:idMember/photos/count</td>
        <td>idMember</td>
        <td>Number of picture (int)</td>
    </tr>
<tr>
        <td>Modifie le prénom et nom d'un membre en particiulier</td>
        <td>PUT</td>
        <td>/membres/:idMember/update</td>
        <td>idMember, first_name, last_name</td>
        <td></td>
    </tr>
<tr>
        <td>Supprime une photo d'un membre</td>
        <td>DELETE</td>
        <td>/membres/:idMember/eliminate/photo</td>
        <td>idMember, photo</td>
        <td></td>
    </tr>
<tr>
        <td>Récupère le grade d'un membre en particulier</td>
        <td>GET</td>
        <td>/membres/:idMember/grade</td>
        <td>idMember</td>
        <td>Grade</td>
    </tr>
<tr>
        <td>Met à jour le grade d'un membre</td>
        <td>PUT</td>
        <td>/membres/:idGrade</td>
        <td>idMember, user</td>
        <td>Grade</td>
    </tr>

</table>





> ### ▶ Page du login

<table>
<tr>
        <th>Description</th>
        <th>Méthode</th>
        <th>Chemin</th>
        <th>Input</th>
        <th>Output</th>
    </tr>
<tr>
        <td>Permet à l'utilisateur de s'identifier</td>
        <td>POST</td>
        <td>/login</td>
        <td>username, password</td>
        <td></td>
    </tr>
<tr>
        <td>Crypte le nouveau mot de passe de connexion choisit par l'utilisateur</td>
        <td>POST</td>
        <td>/:user/password</td>
        <td>username, oldpassword, newpassword</td>
        <td>new crypted password</td>
    </tr>
<tr>
        <td>Modifie le nom d'utilisateur en vérifiant le mot de passe</td>
        <td>POST</td>
        <td>/:user/username</td>
        <td>username, password, user/td>
        <td>newpassword</td>
    </tr>


</table>


> ### ▶ Page des photos

<table>
<tr>
        <th>Description</th>
        <th>Méthode</th>
        <th>Chemin</th>
        <th>Input</th>
        <th>Output</th>
    </tr>
<tr>
        <td>Récupère toutes les photos de l'utilisateur</td>
        <td>GET</td>
        <td>/photos</td>
        <td></td>
        <td>renvoie une list de toutes les photos</td>
    </tr>
<tr>
        <td>Supprime une photo du stockage</td>
        <td>GET</td>
        <td>/photos/:idPhoto</td>
        <td>idPhoto</td>
        <td>renvois un numero de status si réussis (200)</td>
    </tr>
</table>




## Test de l'API

Pour tester les différentes API de notre site web, nous avons établi un system de test automatique qui se lance automatiquement via le code workflow présent dans le fichier `ProjetIntegration/.github/workflows/node.yml`. <br>
On y créer une base de donnée fictive dans un conteneur et ainsi nous pouvons tester chaque requètes pour chaque api.  <br>
> Voici un exemple de test sur une requète d'API : 

> ![test API](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/caputetestAPI.png)

Vous pouvez trouvez plus d'informations sur les test d'api ici (lien à mettre)

## Documentation de l'API

Afin de documenter l'API nous avons opter pour une documentation de chaque API selon les règles classique de documentation contenant les informations de bases(auteur, paramètre et la méthode)
 
> Voici un exemple d'une de nos documentation d'API

> ![documentation API](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/caputedocuAPI.png)


Ainsi chaque API à sa description directement dans le code ce qui facilite la compréhension des requètes.
De plus une description complémentaire des différentes requètes et leurs réponses est disponible ici(lien pas encore créer) 

## Règles de nommages 

Afin de rendre le code universel et facile à comprendre nous avons établi des règles de nommages. <br>
Vous pouvez trouver les différentes règles de nommages dans la section bonne pratique ou en cliquant sur ce [lien](https://github.com/ikramjaujate/ProjetIntegration/wiki/Bonnes-pratiques#nommage-des-api--doc) 




