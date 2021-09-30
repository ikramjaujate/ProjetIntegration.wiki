# En tant qu'utilisateur, je souhaite pouvoir assigner l'action des caméras pour chaque grade afin de.

## Responsable
Clémentine

## Durée estimée
3h

## Description 

Il doit être possible d’assigner l’action de chaque camera pour chaque grade. 
L’action représente la réaction de la camera face au grade de la personne qui se trouve devant la camera. Soit la camera refuse la personne et la porte ne s’ouvre pas, soit la camera autorise la personne, et la porte s’ouvre. 
Il est également possible de placer une notification sur une camera pour un grade. Cela signifie que lorsqu’une personne avec son grade passe devant la camera, une notification est automatiquement envoyée à l’administrateur, qui aura ensuite la possibilité d’avertir le personnel. 

Lors de la création d’un grade, l’action par défaut de chaque camera est de refuser le grade. 


## Pré-conditions

* La page des grades doit exister auparavant
* Avoir lié au moins une caméra à la base de données (peut être hardcodé)


##  Critères d’acception 

En tant qu’utilisateur, 
Je veux assigner une action pour chacune des cameras pour un grade donné 
Afin de pouvoir pouvoir gérer les accès des personnes par grade . 

> <u>Scénario 1</u> : le bouton d'une caméra pour un grade est mis sur autorisé <br>
Etant donné que * le bouton est mis sur autorisé* <br>
Lorsque *le client appuie sur envoyer* <br>
Alors *les données sont envoyées par mail* <br>
Et *sont enregistrés dans la DB*


## Taches techniques 
- lier la DB (lier les caméras pour savoir si elles doivent refuser  le grade ou pas) 
- Implémenter la page web

## Maquette(s)

Page reprenant tous les grades actuels avec leurs autorisations avec possibilité de rajouter un grade : 

![grades 1](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Grades.png)

Page reprenant ensuite la manière dont il sera possible d'assigner une action pour chacune des caméras pour un grade donné : 

![grades 3](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Grades4.png)
