# En tant qu'utilisateur, je souhaite pouvoir assigner l'action des caméras pour chaque grade afin de pouvoir gérer les permissions qu'un grade peut avoir face à chacune des caméras.

## 👩🏽 Responsables

<u>Responsable de la US</u> : Clémentine Sacré <br>
<u>Vérificateur de la US</u> : Miguel Antoons 

## ⏰ Durées
<u>Durée estimée par le responsable</u> : 3 heures <br>
<u>Durée estimée avec le vérificateur</u> : 5 heures <br>
<u>Durée réelle</u> : ?

## 📝 Description 

Il doit être possible d’assigner l’action de chaque caméra pour chaque grade via une page web. <br>
L’action représente la réaction de la caméra face au grade de la personne qui se trouve devant la caméra. <br>
Soit la caméra refuse la personne et la porte ne s’ouvre pas, soit la caméra autorise la personne, et la porte s’ouvre. <br>
Lors de la création d’un grade, l’action par défaut de chaque caméra est de refuser le grade.

Il est également possible d'activer une notification sur une caméra pour un grade. Cela signifie que lorsqu’une personne avec le grade en question passe devant la caméra, une notification est automatiquement envoyée à l’administrateur ainsi qu'au personnel, afin de spécifier la présence de la personne possédant le grade à un certain endroit. 

L'attribution des accès aux caméras se fait donc au travers de grades, cela permet de regrouper les membres ayant les mêmes permissions.



## 📌 Pré-conditions

* Logique 
   * La *page des grades* doit exister auparavant
   * Un *grade* au moins doit exister
   * Une *caméra* au moins doit exister

* Technique
   * La *table grades* (contient les différents grades existants) doit exister dans la base de données
   * La *table caméras* (contient les différentes caméras existantes) doit exister dans la base de données
   * La *table access* (contient les accès des grades pour chaque caméra) doit exister dans la base de données


## 🔓 Critères d’acceptation 

En tant qu’utilisateur, <br>
Je veux assigner une action pour chacune des caméras pour un grade donné <br> 
Afin de pouvoir pouvoir gérer les accès des personnes par grade.

> <u>Scénario 1</u> : le bouton d'une caméra pour un grade est mis sur autorisé <br>
Etant donné que **le bouton est mis sur autorisé**, <br>
Lorsque l'utilisateur **sauvegarde son choix**, <br>
Alors **la caméra autorisera le grade lorsqu'il passera devant cette dernière**, <br>
> Et **les données sont enregistrées dans la DB**

> <u>Scénario 2</u> : le bouton d'une caméra pour un grade est mis sur refusé <br>
Etant donné que **le bouton est mis sur refusé**, <br>
Lorsque l'utilisateur **sauvegarde son choix**, <br>
Alors **la caméra n'autorisera plus le grade lorsqu'il passera devant cette dernière**, <br>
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
Etant donné que **le bouton "sauver" est activé**, <br>
Lorsque l'utilisateur **sauvegarde son choix**, <br>
Alors **toutes les modifications sont sauvegardées dans la DB**, <br>
> Et un **message de confirmation est affiché à l'écran**

> <u>Scénario 6</u> : la modification des données est annulée via un bouton "annuler" <br>
Etant donné que **le bouton "annuler" est activé**, <br>
Lorsque l'utilisateur **annule son choix**, <br>
Et qu'il valide la demande de confirmation, 
Alors **toutes les modifications sont annulées**, <br>
Et **aucune information n'est sauvée dans la DB**, <br>
Et **les actions des caméras restent intactes en gardant le dernier modèle sauvé**, <br>
> Et **l'utilisateur est renvoyé sur la page des grades**

### Checklist de validation de la US

- [ ] En tant qu'utilisateur, je m'attends à ce que lorsque je clique sur modifier un grade, la liste des caméras existantes s'affiche.
- [ ] En tant qu'utilisateur, je m'attends à ce que lorsque la liste des caméras s'affiche, leur action actuelle s'affiche à côté, ainsi que la présence d'une notification ou non.
- [ ] En tant qu'utilisateur, je m'attends à pouvoir cliquer sur un switch, afin de décider de l'action de la caméra en question, soit autoriser, soit refuser.
- [ ] En tant qu'utilisateur, je m'attends à ce que lorsque je clique sur le switch et que je sauve mon choix, l'action de la caméra change.
- [ ] En tant qu'utilisateur, je m'attends à pouvoir cliquer sur une notification, afin de spécifier si la présence du grade devant une caméra doit être alertée à l'administrateur et au personnel ou non.
- [ ] En tant qu'utilisateur, je m'attends à ce que lorsque j'active la notification et que je sauve mon choix, l'administrateur ainsi que le personnel soit averti lorsque le grade passe devant la caméra en question.
- [ ] En tant qu'utilisateur, je m'attends à ce que lorsque je désactive la notification et que je sauve mon choix, personne ne doit être averti lorsque le grade passe devant la caméra en question.
- [ ] En tant qu'utilisateur, je m'attends à ce que lorsque j'appuie sur "sauver", je reçoive un message de confirmation concernant la réussite de mon action et que toutes les modifications que je viens d'appliquer soient sauvegardées.
- [ ] En tant qu'utilisateur, je m'attends à ce que lorsque j'appuie sur "annuler", je reçoive un demande de confirmation, et si je valide cette dernière, toutes les modifications que je viens d'appliquer soient annulées, et que le modèle précédent soit gardé.


## 🛠 Tâches techniques 
* Lier la DB
* Implémenter la page web
* Implémenter un bouton de sauvegarde
* Implémenter la/les API(s) ([[ci-dessous|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-23/_edit#-api]])


## 🖼 Maquette(s)

Page reprenant tous les grades actuels avec leurs autorisations avec possibilité de rajouter un grade : 

![grades 1](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Grades.png)

Lorsqu'on clique sur un des grades ci-dessus, il est possible de visualiser l'action de chacune des caméras pour le grade en question : 

![grades 2](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Grades3.png)

Et lorsqu'on clique sur le bouton modifier ci-dessus (✏️), il est possible de modifier l'action pour chacune des caméras pour un grade donné, et également activer ou désactiver une notification : 

![grades 3](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Grades4.png)
<br><br> ```➝ cette 3e maquette est donc ce qui doit être réalisé pour cette US, les 2 maquettes précédentes devant donc exister préalablement.```

> Il faut essayer de se conformer au mieux à la maquette, mais il est possible de l'adapter dans le cas où certains éléments seraient manquants. <br>
> C'est la structure de la maquette qui est à suivre, le code couleur en revanche n'est pas le bon.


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


