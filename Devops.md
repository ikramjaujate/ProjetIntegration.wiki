# DevOps
Nous avons implémenté plusieurs éléments dans le cadre de DevOps / du cours de Monsieur Castiaux :


1. Nous avons utilisé les GitHub Actions afin d'automatiser plusieurs éléments  : 
   1. Nous automatisons les tests du backend.
   Pour ce faire, l'action est déclenchée lors d'un ```PUSH``` sur la branche develop, notre branche principale. <br>
   Cela lance les test du backend qui nécessite de passée pour pouvoir passer à l'étape suivante.
   <img src="https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/WorkflowBackend.PNG" alt="Girl in a jacket" width="600">

   2. Ensuite, avec une autre action et grâce à un script automatisée, nous 'buildons' notre application frontend et la déplaçons dans le backend.
   <img src="https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/WorkflowVPS.PNG" alt="Girl in a jacket" width="600">

   3. Ensuite, le dossier backend au complet est envoyée sur le VPS 

   4. Finalement, nous redémarrons les services adéquats. 

✅ Si toutes les étapes ci-dessous se font sans problèmes, le déploiement s'effectue correctement.

❌ Si l'une des étapes ci-dessous ne s'effectuent pas comme attendu, alors le déploiement n'a pas lieu.

2. L'utilisation d'une infrastructure as code tel que Docker, permet également d'appliquer le DevOps, il facile le déploiement et la maintenance de l'application.
3. Nous fournissons au client des fonctionnalités finies toutes les 2 semaines, ce qui nous permet d'avoir un feedback rapide des utilisateurs
4. Nous utilisons un système de branche GitHub, afin de développer en toute sécurité chacune des fonctionnalités (détail sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/GitFlow]]).
5. Pair-programming / pair-review
6. "Co-Authored-By" <br>
   Nous effectuons du pair programming / pair review et pour mettre cela en place, nous utilisons la fonctionnalité  : 
   >Co-Authored-By: *nom* <*adresse mail*> 

   qui nous permet de mettre ça en place.