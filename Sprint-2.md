Scrum Master du Sprint : *Julie Fino*

## Sprint Planning Meeting - _Ikram Jaujate Ouldkhala_ : 

### US choisies & heures totales
4. En tant que secrétaire, je souhaite pouvoir créer des utilisateurs via une caméra afin de leur permettre de déverrouiller la porte.<br>
```Durée : 10h```
5. En tant qu'utilisateur, je souhaite pouvoir créer des grades afin de donner des droits à certains utilisateurs pour certaines portes  <br>
```Durée : 5h```
6. En tant qu’utilisateur, je souhaite avoir une interface regroupant les caméras afin de pouvoir surveiller les portes. <br>
```Durée : 10h```
7. En tant qu’utilisateur, je souhaite que la serrure se déverrouille automatiquement si j’ai le bon grade afin d'accéder à l'établissement  <br>
```Durée : 30h```
8. En tant qu’utilisateur, je souhaite voir ma caméra à distance afin de voir ce qu'il se passe devant la porte. <br>
```Durée : 17h```
11. En tant qu’utilisateur, je souhaite connaître rapidement l’état de ma caméra à distance afin de savoir si elle est fonctionnelle. <br>
```Durée : 3h```
12. En tant qu’utilisateur je souhaite pouvoir éteindre ma caméra à distance afin d'économiser de l'énergie. <br>
```Durée : 2h```
13. En tant qu’utilisateur, je souhaite pouvoir allumer ma caméra à distance afin de permettre aux utilisateurs acceptés de rentrer dans l'établissement <br>
```Durée : 2h```
14. En tant qu’utilisateur, je souhaite être informé lorsque ma caméra s’éteint afin de pouvoir la réactiver. <br>
```Durée : 3h```
15. _None_ <br>
16. En tant qu'utilisateur, je souhaite voir combien de caméra j'ai afin de pouvoir choisir laquelle utiliser. <br>
```Durée : 5h```
17. En tant qu'utilisateur, je souhaite pouvoir choisir la caméra à voir en live afin de voir ce qu'il se passe devant l'entrée<br>
```Durée : 2h```
19. En tant qu’utilisateur, je souhaite que ma caméra s’allume lorsqu’il y a un mouvement devant elle afin de reconnaitre les éventuelles personnes qui souhaiteraient rentrer
```Durée : 5h```
20. En tant qu’utilisateur, je souhaite pouvoir m’identifier afin d’accéder à mes données personnelles.<br>
```Durée : 10h```
23. En tant qu'utilisateur, je souhaite pouvoir assigner l'action des caméras pour chaque grade afin de pouvoir gérer les permissions qu'un grade peut avoir face à chacune des caméras.<br>
```Durée : 3h```

Total estimé : ```107h```
<br>
Total réel : ```100h21```

### Aspects intéressants du déroulement

Le but de ce sprint est de continuer les éléments principaux du projet comme la reconnaissance et la gestion des permissions.<br>
La création des utilisateurs est une étape indispensable pour la reconnaissance faciale et l'une des premières choses à mettre en place. <br>
Un premier jet sur la gestion de la porte via un petit servo-moteur utilisé comme prototype.<br>
De plus, la gestion des cameras comme par exemple allumer, éteindre et gérer les accès des cameras sont à réaliser pour ce sprint. <br>

## Daily Scrum - *Julie Fino* : 

### Communication durant le sprint 

La communication durant ce print s'est principalement faite via notre groupe Messenger et server Discord, ceci nous permet de répondre instantanément aux autres membres du groupes en cas de questions/problèmes.

### Daily Scrum Meeting

Etant une équipe de 7 personnes ayant des horaires différents, il est difficile pour nous de trouver un moment chaque jour afin de réaliser un daily scrum meeting. Nous profitons donc du jeudi où l'on se retrouve afin de faire le point sur le projet.
 
```Jeudi 14 octobre``` : Topo sur ce qui a été réalisé, rappel sur les différentes parties du wiki à remplir (distribution de ces tâches).
 
```Mercredi 20 octobre``` : Topo sur ce qui a été réalisé, préparation de la démo de jeudi 21/10 (ce qui va être montré, dit ainsi que nos éventuelles questions).
 
```Jeudi 21 octobre``` : Fin du sprint 2, nous regardons ce qui a été réalisé, ce qui reste à finir. La démo est réalisée, nous préparons le sprint 3 (sprint planning) et faisons une review de ce sprint-ci.

## Sprint Review - *Cécile Bonnet* :
### Comment s'est passé la démonstration ? 
Dans l'ensemble, la demonstration s'est bien passée. Nous avons eu des de remarques très constructives de la part des professeurs que nous avons prises en compte pour le prochain sprint. 

👉🏼 **Démonstration du cervo-moteur** : Corentin a montré que lorsque la caméra de la webcam le reconnait, le servo-moteur fait un demi tour puis après 10s revient à sa position initiale.  
_Remarques_ :  
* Y a t'il déjà quelque chose de mis en place pour empêcher que la porte se referme sur les gens ?  

👉🏼 **US23** : Clémentine a présenté sa page des grades dans laquelle elle a rajouté la possibilité d'autoriser/refuser le garde sur les différentes caméras d'une zone.  
_Remarques_ : 
* Ajouter un fonction de tri pour faciliter le monitoring lorsque le nombre de caméra augmente.
* Changer les images des grades car elles se confondent avec des profils privés.
* Pouvoir changer l'ordre des cartes de grades. 
* Avoir un top3 des grades les plus hauts au dessus.
* Avoir la possibilité d'autoriser toutes les caméras pour un grade. 
  
👉🏼 **US 10/11** : Clémentine et Ikram ont présenté une page dans laquelle elles pouvaient arrêter le flux vidéo de la caméra et le faire repartir au clic d'un bouton.    
_Remarque_  : _Pas de remarques_

👉🏼 **US 5** : Cécile a présenté sa page d'acceuil regroupant l'ensemble des caméras enregistrées dans la base de données ainsi que leur statut.   
_Remarque_ :  
* L'US est trop grande il faut la recouper en plus petites. 
* Il faudrait que toutes les caméras et leur état soient sortis du menu déroulant afin que ce soit plus clair.
* Rajouter des statuts pour les caméras plus précis que ON et OFF. 

### Impact sur le projet et avis du client  
  
Suite à la dernière réunion avec le client, nous avons eu son retour sur l'état d'avancement de notre projet. Ses remarques sont les suivantes :  
  
**Page Acceuil** :     
  
📍 Eviter les clic superflus.   
📍 Attention au CSS de la page d'acceuil qui ne match pas avec le reste des pages.  
  
**Barre de Navigation** :  
      
📍 Attention à la taille des icones.  
📍 Avoir un retour de notre position dans les pages dans la barre de navigation.

**Page Grades** :  
      
📍 Avoir un champ de recherche pour trouver une caméra dans un garde.   
📍 Pouvoir faire un tri sur l'ordre des caméras selon différents critères tels que le nom, l'état, les notifications...  
📍 Pouvoir autoriser/refuser toutes les caméras dans les grades.  
  
**Enregistrement de photos** :  
    
📍 Compresser les images pour une application plus green.  
📍 Exporter les images depuis un serveur.   
  
**Reconnaissance faciale** :     
    
📍 Attention que charger toutes les photos lors de la reconnaissance risque de faire ralentir l'application.  

**Notes générales** :   
   
📍 Rapidement lancer le déploiement afin de gérer les problèmes dû au VPS. 
📍 Faire du lintage afin de d'avoir un rapport détaillé de ce qui a été push dans Github.    
📍 Attention de ne pas push les .env.



## Sprint Rétrospective - *Clémentine Sacré* : 

### Ce qui a bien/mal fonctionné durant le Sprint

🟢 La ```COMMUNICATION``` est très bonne au sein de notre groupe, nous mettons souvent en commun nos idées et nos questions ; nous nous entendons très bien, ce qui fait que nous sommes amenés à discuter très souvent, et que nous n'hésitons par à partager nos incertitudes. La plupart des US sont réalisées à plusieurs, et souvent à chaque fois avec des personnes différentes, ce qui permet à chacun de toucher un peu à tout et de se mettre au courant sur la plupart du projet.

🟢 Le ```NOMBRE DE PERSONNES TRAVAILLANT SUR UNE US``` est très bien, il varie entre 1 et 3, nous essayons d'éviter de faire plus sauf cas contraire, et cette organisation nous va très bien, étant donné qu’au delà de 3 personnes, la productivité de chacun diminue. 

🔴 Un point qui s'est moins bien passé, c'est la ```VERIFICATION DES BRANCHES SUR GITHUB```. Nous essayons de mettre en place le review des différentes branches, mais c'est encore nouveau pour nous, pour l'instant nous avons encore le réflexe de merge sans forcément attendre le retour de quelqu'un. Etant donné que nous travaillons généralement à plusieurs sur une US, nous sommes déjà plusieurs à passer sur le code inconsciemment, ce qui nous tente à ne pas faire vérifier le code.

🔴 De plus, nous avons fait des ```MERGES LA VEILLE DU SPRINT REVIEW```, ce qui est une très mauvaise idée, car nous avons dû régler des problèmes de dernière minute. Ce n'était pas catastrophique non plus, mais suffisant pour nous motiver à revoir cette partie.


### Idées d’amélioration

Notre groupe ayant déjà trouvé une bonne méthode de travail, nous n'avons pas énormément de points à améliorer ;

Afin d'essayer de régler le problème de review, nous avons décidé de choisir le ```VERIFICATEUR DE CHAQUE US DES LE DEBUT DU SPRINT```, ce qui permettra au groupe qui implémente l'US de prévenir le vérificateur lorsque la branche est prête à être mergée, et de lui laisser quelques heures afin de review la branche, avant de finalement merge. 

Pour éviter le second problème de merge trop tard, nous nous sommes mis l'objectif d'```APPLIQUER LES MERGES AU MAXIMUM LE MARDI SOIR``` avant le Sprint Review du jeudi. Cela permettra d'avoir le temps de régler les soucis dû au merge, et de laisser chaque membre du site repasser sur son code afin de vérifier que tout agit toujours comme attendu.

Comme cité ci-dessus, la plupart de nos US sont réalisées à plusieurs, or une seule personne commit les changements appliqués. Pour régler ce soucis, nous avons décidé de mettre en place un élément conseillé par Monsieur Castiaux, et c'est le fait de noter ```"Co-Authored-By" DANS LE BODY DU COMMIT```, suivi du nom et de l'adresse du co-responsable de l'US. Cela permet de voir de manière plus précise tous les participants aux différents commits.

Un point qui pourrait également être amélioré est la présence de ```DAILY SCRUM MEETING```, qui est dure à maintenir étant donné que c'est compliqué de trouver des heures où nous sommes tous les 7 présents, et de plus le concept de Daily Scrum est quelque peu obsolète dans notre cas, étant donné que nous ne travaillons pas ce cours tous les jours, et que nous n'avons donc pas forcément quelque chose à montrer tous les jours.