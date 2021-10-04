# En tant qu'utilisateur, je souhaite pouvoir assigner l'action des caméras pour chaque grade afin de pouvoir gérer les permissions qu'un grade peut avoir face à chacune des caméras.

## 👩🏽 Responsables

<u>Responsable de la US</u> : Clémentine Sacré <br>
<u>Vérificateur de la US</u> : Miguel Antoons 

## ⏰ Durées
<u>Durée estimée par le responsable</u> : 3 heures <br>
<u>Durée estimée avec le vérificateur</u> : 5 heures <br>
<u>Durée réelle</u> : ?

## 📝 Description 

Il doit être possible d’assigner l’action de chaque caméra pour chaque grade. 
L’action représente la réaction de la caméra face au grade de la personne qui se trouve devant la caméra. 
Soit la caméra refuse la personne et la porte ne s’ouvre pas, soit la caméra autorise la personne, et la porte s’ouvre. <br>
Lors de la création d’un grade, l’action par défaut de chaque caméra est de refuser le grade.

Il est également possible d'activer une notification sur une caméra pour un grade. Cela signifie que lorsqu’une personne avec le 
grade en question passe devant la caméra, une notification est automatiquement envoyée à l’administrateur ainsi qu'au personnel, 
afin de spécifier la présence de la personne possédant le grade à un certain endroit. 


## 📌 Pré-conditions

* Logique 
   * La page des grades doit exister auparavant
   * Avoir lié au moins une caméra à la base de données (peut être hardcodé)
   * Un grade au moins doit exister

* Technique
   * La table grades (contient les différents grades existants) doit exister dans la base de données
   * La table caméras (contient les différentes caméras existantes) doit exister dans la base de données
   * La table access (contient les accès des grades pour chaque caméra) doit exister dans la base de données


## 🔓 Critères d’acceptation 

En tant qu’utilisateur, <br>
Je veux assigner une action pour chacune des caméras pour un grade donné <br> 
Afin de pouvoir pouvoir gérer les accès des personnes par grade.

> <u>Scénario 1</u> : le bouton d'une caméra pour un grade est mis sur autorisé <br>
Etant donné que **le bouton est mis sur autorisé**, <br>
Lorsque l'utilisateur **sauvegarde son choix**, <br>
Alors **la caméra autorisera le grade lorsqu'il passera devant**, <br>
> Et **les données sont enregistrées dans la DB**

> <u>Scénario 2</u> : le bouton d'une caméra pour un grade est mis sur refusé <br>
Etant donné que **le bouton est mis sur refusé**, <br>
Lorsque l'utilisateur **sauvegarde son choix**, <br>
Alors **la caméra n'autorisera plus le grade lorsqu'il passera devant**, <br>
> Et **les données sont enregistrées dans la DB**

> <u>Scénario 3</u> : le bouton de notification pour une caméra est activé <br>
Etant donné que **le bouton est mis sur activé**, <br>
Lorsque l'utilisateur **sauvegarde son choix**, <br>
Alors **le personnel recevra une notification lorsque le grade passera devant la caméra en question**, <br>
> Et les **données sont enregistrées dans la DB**

> <u>Scénario 4</u> : le bouton de notification pour une caméra est désactivé <br>
Etant donné que **le bouton est mis sur désactivé**, <br>
Lorsque l'utilisateur **sauvegarde son choix**, <br>
Alors **le personnel ne recevra plus aucune une notification lorsque le grade passera devant la caméra en question**, <br>
Et les **données sont enregistrées dans la DB**

> <u>Scénario 5</u> : la modification des données est sauvegardée via un bouton "sauver" <br>
Etant donné que **le bouton pour sauvegarder les données est activé**, <br>
Lorsque l'utilisateur **sauvegarde son choix**, <br>
Alors **toutes les modifications sont sauvegardées dans la DB**, <br>
> Et un **message de confirmation est affiché à l'écran**

> <u>Scénario 6</u> : la modification des données est annulée via un bouton "annuler" <br>
Etant donné que **le bouton annuler est activé**, <br>
Lorsque l'utilisateur **annule son choix**, <br>
Alors **toutes les modifications sont annulées**, <br>
Et **aucune information n'est sauvée dans la DB**, <br>
Et **les actions des caméras restent intactes en gardant le dernier modèle sauvé**, <br>
> Et un **message de confirmation est affiché à l'écran** 


## 🛠 Tâches techniques 
* Lier la DB
* Implémenter la page web
* Implémenter un bouton de sauvegarde
* Implémenter la/les API(s)


## 🖼 Maquette(s)

Page reprenant tous les grades actuels avec leurs autorisations avec possibilité de rajouter un grade : 

![grades 1](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Grades.png)

Page reprenant ensuite la manière dont il sera possible d'assigner une action pour chacune des caméras pour un grade donné : 

![grades 3](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Grades4.png)


## 📤 API

### Récupération des informations des caméras pour un grade 

```
URL: /api/grades/:grade/cameras
METHOD: GET
```

Cette requête permet de récupérer les informations concernant les caméras pour un grade donné.
On récupère l'action actuelle de la caméra (soit refuser le grade, soit l'accepter) et également la présence ou non d'une notification sur une caméra en particulier.

Les données reçues pour chaque caméra pour un grade donné sont : l'```id```, l'```action```, la présence de ```notification```.

✅ Si la requête est correcte, alors les informations actuelles concernant chacune des caméras pour le grade s'affichent. <br>
❌ Si la requête est erronée, alors un message d'erreur s'affiche à la place de là où les informations concernant les caméras auraient du apparaitre.



### Modification des informations d'une caméras pour un grade 

```
URL: /api/grades/:grade/cameras/:camera
METHOD: POST
```

Cette requête permet de modifier les informations concernant une caméras pour un grade donné.
On peut modifier l'action de la caméra (soit refuser le grade, soit l'accepter) et également placer une notification pour le grade sur une caméra en particulier.

Les données modifiable pour une caméra pour un grade donné sont : l'```action``` et la présence de ```notification```.

✅ Si la requête est correcte, alors un pop-up de confirmation de la modification des informations apparaitra lorsqu'on sauvegardera toutes les modifications appliquées. <br>
❌ Si la requête est erronée, alors un pop-up contenant un message d'erreur spécifiant que les données n'ont pas été modifiée apparaitra lorsqu'on tentera de sauvegarder toutes les modifications appliquées.


