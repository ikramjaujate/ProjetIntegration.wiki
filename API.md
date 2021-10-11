# API

Différentes API à implémenter : 

<table>
    <tr>
        <th>Description</th>
        <th>Méthode</th>
        <th>Chemin</th>
        <th>Input</th>
        <th>Output</th>
    </tr>
    <tr>
        <th>Récupère les informations des différents grades existants</th>
        <th>GET</th>
        <th>/grades</th>
        <th></th>
        <th>nom, couleur associée, nombre de caméras autorisées et refusées</th>
    </tr>
    <tr>
        <th>Récupère le nombre de membres appartenant à un certain grade</th>
        <th>GET</th>
        <th>/grades/members</th>
        <th></th>
        <th>nombre membres</th>
    </tr>
    <tr>
        <th>Récupère les actions de chacune des caméras pour un grade donné</th>
        <th>GET</th>
        <th>/grades/:idGrade/cameras</th>
        <th></th>
        <th>idAccess, idProfile, CA.name, allowed, notification</th>
    </tr>
    <tr>
        <th>Crée un nouveau grade</th>
        <th>PUT</th>
        <th>/grades</th>
        <th></th>
        <th></th>
    </tr>
    <tr>
        <th>Récupère les différentes couleurs existantes pour la création/modification de grade</th>
        <th>GET</th>
        <th>/grades/colors</th>
        <th></th>
        <th>idcolor, codecolor</th>
    </tr>
</table>
