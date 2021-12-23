# DevOps
Nous avons implémenté plusieurs éléments dans le cadre de DevOps / du cours de Monsieur Castiaux :


1. Nous avons utilisé les GitHub Actions afin d'automatiser plusieurs éléments  : 
   1. Nous automatisons les tests du backend.
Pour ce faire, l'action est déclenchée lors d'un ```PUSH``` sur la branche develop, notre branche principale. <br>
Cela lance les test du backend qui nécessite de passée pour pouvoir passer à l'étape suivante.
<img src="https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/WorkflowBackend.PNG" alt="Girl in a jacket" width="600">

2. Ensuite, grâce à un script automatisée, nous 'buildons' notre application frontend et la déplaçons dans le backend.

3. Ensuite, le dossier backend au complet est envoyée sur le VPS 

4. Finalement, nous redémarrons les services adéquats. (Application)

✅ Si toutes les étapes ci-dessous se font sans problèmes, le déploiement s'effectue correctement.

❌ Si l'une des étapes ci-dessous ne s'effectuent pas comme attendu, alors le déploiement n'a pas lieu.

L'utilisation d'une infrastructure as code tel que Docker, permet également d'appliquer le DevOps, il facile le déploiment et la maintenance de l'application.
 
. Nous fournissons au client des fonctionnalités finies toutes les 2 semaines, ce qui nous permet d'avoir un feedback rapide des utilisateurs
9. Nous utilisons un système de branche github (lien vers la page qui détaille ça)
10. Pair-programming / pair-review
10. Respect de la structure d'un commit
>titre
>pourquoi faire ces changements

10. "co-auhtored-by" <br>
> Nous effectuons du pair programming / pair review et pour mettre cela en place, nous utilisons la fonctionnalité Co-Authored-By: *nom* <*adresse mail*> qui nous permet de mettre ça en place.




