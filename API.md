## Description des API : 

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


***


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
        <td></td>
    </tr>
</table>


***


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
        <td> id_member, id_grade; first_name, last_name, name_grade, name_color </td>
        <td></td>
    </tr>
<tr>
        <td>Permet de supprimer un membre via son ID</td>
        <td>DELETE</td>
        <td>/members/:idMember</td>
        <td></td>
        <td>STATUS CODE : 200</td>
    </tr>
</table>