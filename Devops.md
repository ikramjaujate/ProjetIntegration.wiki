# DevOps
Nous avons implémenté plusieurs éléments dans le cadre de DevOps / du cours de Monsieur Castiaux :

1. Nous avons utilisé les workflow yml de GitHub afin d'automatiser plusieurs éléments  : 
   1. Nous automatisons les tests du backend 
Pour ce faire, le workflow est déclenché lors d'un ```PUSH``` sur la branche develop, notre branche principale. <br>
Cela lance les test d'intégration.
<img src="https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/WorkflowBackend.PNG" alt="Girl in a jacket" width="600">

   2. Nous automatisons le déploiement sur le VPS
déclenchés lors d'un PUSH sur la develop
* build du frontend et déplacement dans le backend
* push du backend sur le VPS
* relancement des services adéquats du VPS

  

--> Si les tests du points a ne passent pas, alors le déploiement au point b n'a pas lieu

2. Nous utilisons docker 
8. Nous fournissons au client des fonctionnalités finies toutes les 2 semaines, ce qui nous permet d'avoir un feedback rapide des utilisateurs
9. Nous utilisons un système de branche github (lien vers la page qui détaille ça)
10. Pair-programming / pair-review
10. Respect de la structure d'un commit
>titre
>pourquoi faire ces changements

10. "co-auhtored-by" <br>
Afin de bien montrer les différents responsables des morceaux de code compris dans le projet, nous utilisons l'instruction suivante : 
> Co-authored-By *nom* <*adresse mail*>



- review avant les merges
- deploiement
- build
- acceptence des test
- bugfix( ??)

- explication des actions sur github
--> si ils passent - mettre screen

