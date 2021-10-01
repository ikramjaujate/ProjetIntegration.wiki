# En tant qu'utilisateur, je souhaite pouvoir assigner l'action des caméras pour chaque grade afin de pouvoir gérer les permissions qu'un grade peut avoir face à chacune des caméras.

## 👩🏽 Responsables

<u>Responsable de la US</u> : Clémentine Sacré <br>
<u>Vérificateur de la US</u> : Miguel Antoons 

## ⏰ Durées
<u>Durée estimée par le responsable</u> : 3 heures <br>
<u>Durée estimée par le vérificateur</u> : 5 heures <br>
<u>Durée réelle</u> : ?

## 📝 Description 

Il doit être possible d’assigner l’action de chaque caméra pour chaque grade. 
L’action représente la réaction de la caméra face au grade de la personne qui se trouve devant la caméra. Soit la caméra refuse la personne et la porte ne s’ouvre pas, soit la caméra autorise la personne, et la porte s’ouvre. 
Il est également possible de mettre une notification sur une caméra pour un grade. Cela signifie que lorsqu’une personne avec le grade en question passe devant la caméra, une notification est automatiquement envoyée à l’administrateur ainsi qu'au personnel, afin de spécifier la présence de la personne à un certain endroit. 

Lors de la création d’un grade, l’action par défaut de chaque caméra est de refuser le grade. 


## 📌 Pré-conditions

* La page des grades doit exister auparavant
* Avoir lié au moins une caméra à la base de données (peut être hardcodé)
* Un grade au moins doit exister


## 🔓 Critères d’acceptation 

En tant qu’utilisateur, 
Je veux assigner une action pour chacune des cameras pour un grade donné 
Afin de pouvoir pouvoir gérer les accès des personnes par grade . 

> <u>Scénario 1</u> : le bouton d'une caméra pour un grade est mis sur autorisé <br>
Etant donné que **le bouton est mis sur autorisé** <br>
Lorsque **le client appuie sur envoyer** <br>
Alors **les données sont envoyées par mail** <br>
Et **sont enregistrés dans la DB**


## 🛠 Tâches techniques 
- lier la DB (lier les caméras pour savoir si elles doivent refuser  le grade ou pas) 
- Implémenter la page web

## 🖼 Maquette(s)

Page reprenant tous les grades actuels avec leurs autorisations avec possibilité de rajouter un grade : 

![grades 1](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Grades.png)

Page reprenant ensuite la manière dont il sera possible d'assigner une action pour chacune des caméras pour un grade donné : 

![grades 3](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Grades4.png)
