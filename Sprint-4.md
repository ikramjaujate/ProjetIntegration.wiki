Scrum Master du Sprint : *Ikram Jaujate*

## Sprint Planning Meeting - _Cécile Bonnet_ : 


### Liste des US 

<details>
 
22.En tant qu’utilisateur, je souhaite avoir un indicateur représentant la connexion de ma camera afin de m'assurer qu'elle soit prête à fonctionner .<br>
```Durée : 2H00 ```
 
4.En tant qu’utilisateur, je souhaite pouvoir ajouter/créer des utilisateurs via une caméra afin de leur permettre de déverouiller la porte.<br>
```Durée : 3H00```

16.En tant qu’utilisateur, je souhaite savoir combien de camera j'ai afin de savoir laquelle je veux utiliser.<br>
```Durée : 3H00```

17.En tant qu'utilisateur, je souhaite pouvoir choisir la caméra à voir en live afin de voir ce qu'il se passe devant la porte .<br>
```Durée : 3H00 ```

19.En tant qu’utilisateur, je souhaite que ma caméra s’allume lorsqu’il y a un mouvement devant elle afin de reconnaitre les éventuelles personnes qui souhaiteraient rentrer.<br>
```Durée : 8H00```

30.En tant qu’utilisateur, je souhaite pouvoir modifier mes données personnelles afin de pouvoir gérer mes données personnelles afin de modifier celles si ou non.<br>
```Durée : 10H00```

21.En tant qu’utilisateur, je souhaite avoir un indicateur après ma reconnaissance faciale afin de savoir si l’opération est un succès ou non.<br>
```Durée : 5H00```

22.En tant qu'utilisateur je souhaite avoir un indicateur représentant la connexion de ma caméra afin de m'assurer qu’elle soit prête à fonctionner.<br>
```Durée : 2H00```

24.En tant qu'utilisateur, je souhaite pouvoir pouvoir m'identifier afin d'accéder à mes données personnelles.<br>
```Durée : 5H00```

</details>

```Durée totale : 41H00```


## Daily Scrum Meeting - *Ikram Jaujate* : 

### Communication dans le groupe
Dans la même lignée que les sprints précédents, la plupart des échanges se sont faites via messenger et/ou Discord, ce qui nous permet de répondre rapidement et efficacement aux personnes du groupe en cas de doute ou de problème quelconque.

_Quand ?_

En permanence. Les membres du groupe peuvent poser toutes les questions qu'ils souhaitent.

_Qui ?_

Tout le monde participe aux conversations sur Discord / messenger et nous nous entraidons. Grâce à cette façon de travailler, la communication entre les membres du groupe reste fluide, ce qui nous permet de maintenir ce rythme de travail.

### Daily Scrum Meeting

Aujourd'hui, avec tous les projets que nous avons, il est de plus en plus difficile de trouver un moment où nous sommes tous disponibles. Le jeudi est donc un jour clé pour voir ce qui a été réalisé et pour décider de la suite des événements.

Les daily scrum : 

` Mercredi 10 novembre` : Topo sur ce qui a été réalisé, rappel sur les différentes parties du wiki à remplir  et distribution de ces tâches.

`Mercredi 24 novembre` : Topo sur ce qui a été réalisé, préparation de la démo de jeudi 25/11 (ce qui va être montré, dit ainsi que nos éventuelles questions).

S'agissant d'un groupe qui fonctionne généralement bien et dans lequel chacun est responsable, il n'est pas nécessaire d'organiser plus de réunions que celles organisées.


## Sprint Review - _Aurélien Brille_

### Comment s'est passé la démonstration ?

La démonstration était très efficace et structurée, nous avons pu présenter tout ce que nous souhaitions présenter. Les remarques données ont été notées et bien prises en compte. 

👉🏼 US24 - page du login : l'administrateur est désormais capable de s'identifier pour avoir accès à l'ensemble des fonctionnalités du site.

_Remarques :_
> 1. Pour sécuriser les identifiants, il faudrait générer automatiquement un mot de passe et un identifiant pour l'utilisateur.
> 1. Ne surtout pas donner trop d'infos en cas d'erreur de mot de passe et/ou d'identifiant, juste un message d'erreur sans indication.
> 1. Possibilité de tester la sécurité du login avec l'application vu au laboratoire de sécurité.

👉🏼 US17 - choix de la caméra à voir en live : présentation de la page d'accueil avec le choix de la caméra à visionner.

_Remarques :_
> 1. Corriger la faute d'orthographe sur "ACCUEIL"
> 1. Peut-être judicieux d'ajouter un zone de tri et/ou de recherche pour sélectionner rapidement sa caméra dans le cas ou une entreprise en possède beaucoup.
> 1. Changer le titre et en mettre un plus judicieux ou alors ne pas en mettre du tout, à discuter avec le client.

👉🏼 US30 - modification des données personnelles : présentation du mode daltonien et de la modification du mot de passe admin

_Remarques :_
> 1. Sur la page membre, le vert sur du rouge n'est pas une combinaison de couleurs adéquates.
> 1. Afin de pouvoir différencier les grades, on peut rajouter une texture sur la bannière du grade en plus d'une couleur.

👉🏼 US19 & US21 : Détecteur de mouvement et LEDs : présentation de notre module de porte avec un détecteur de mouvement et ouverture de la porte électroniquement lors d'un succès de la reconnaissance.

_Remarques :_ OK

**Autres Remarques ;**

📍 Base de données : 
1. Les données où sont stockées les données personnelles des utilisateurs doivent être hyper sécurisées.
1. Les communications entre le site et la base de données doivent être chiffrées.
1. Si nous chiffrons tout, alors besoin que d'une seule base de données, dans le cas contraire 2 BDD.
1. Les accès doivent être sécurisés.

📍 RGPD : 
1. On peut stocker les données des utilisateurs tant que nous justifions leurs usages mais lorsqu'un client quitte l'entreprise il à le droit à l'oubli.

📍 Sécurité : 
1. Le port 6060 de la caméra sur le Raspberry doit être sécuriser avec tunnel VPN entre notre app et le Raspberry en plus de chiffrer.
1. Si quelqu'un décide de bloquer la porte physiquement (avec un objet), nous devons être capable d'envoyer une alerte pour prévenir

### Avis du client : 

Suite à la réunion avec le client du 6 décembre pour présenter l'avancement du projet, voici ce que nous avons présenté ;

* Maquette physique de la porte
* Page Login
* Page Settings

_Remarques_ :

1. Mettre une résistance entre le Raspberry et la LED.
1. Vérifier la vidéo mise en ligne

📍 Page Settings

1. En cas de modification du mot de passe, il faudrait déconnecter tous les utilisateurs qui seraient encore connectés excepté la personne qui vient de le modifier.

📍 Pages Members

1. Afficher un identifiant unique afin de distinguer des personnes avec le même nom.
1. Si le membre possède des photos => supprimer les photos avec de pouvoir le supprimer ou alors tout supprimer en cascade.
1. Vérifier que l'utilisateur existe avec de le modifier et renvoyer un status code 200.
1. Corriger les erreurs en console.
1. Faire attention au message renvoyé par l'API, pas d'informations sensibles dans ces informations.
1. Finir le design de la page (formulaire nouveau membre, barres de recherche). Important d'avoir quelque chose qui fonctionne sans log.

📍 Pages grades 

1. Enlever la scrollbar lors de la modification d'un grade.

📍 Code

1. Ne pas faire des query dans des query mais faire chaque query dans une fonction et appeler ces fonctions.
1. Problème car le site se recharge à chaque changement de page.
1. Il est préférable de ne pas faire d'import conditionnel des components dans notre fichier App.js. Très lourd en ressources, uniquement importer quand besoin (= leasing).

📍 Remarques générales

1. Faire en sorte que tout le site soit dans la même thématique. Trop peu de choses se ressemblent (police, couleurs, ...) => Atomisation du CSS.
1. Changer le port 22 qui est défini par défaut.
1. Bien que le port 5430 ne soit pas exposé. Mais ne pas le filtrer car cela donnerait des indices.
1. Supprimer ou modifier les droits du "user" de Postgres.
1. S’entraîner à faire des choses en simultané pour vérifier notre site.

==> Notre client nous a surtout conseiller d'arrêter de développer de nouvelles fonctionnalités pour se concentrer plus sur celles qui sont déjà présentes et les corriger/finaliser.



## Sprint Retrospective - *Alexandre Derwa*


### Introduction 
Lors de ce sprint de 2 semaines nous avons pu réalisé pas mal de taches diverse. Nous avons prit le temps de finaliser les US qui restaient à faire dans le backlog.
Néamoins nous nous sommes plus concentré sur des aspects technique avec les taches techniques et la rédaction du wiki.

### Point positifs et négatifs
🟢 La communication est très bonne au sein de notre groupe, nous mettons souvent en commun nos idées et nos questions ; nous nous entendons très bien, ce qui fait que nous sommes amenés à discuter très souvent, et que nous n'hésitons par à partager nos incertitudes. La plupart des US sont réalisées à plusieurs, et souvent à chaque fois avec des personnes différentes, ce qui permet à chacun de toucher un peu à tout et de se mettre au courant sur la plupart du projet. <br>
🟢 le nombre de personnes sur une US, il varie entre 1 et 3, nous essayons d'éviter de faire plus sauf cas contraire, et cette organisation nous va très bien, étant donné qu’au delà de 3 personnes, la productivité de chacun diminue. <br>
🟢 Cette fois les merges et la vérification des branches s'est très bien passée puisque nous n'avions pas beauccoup d'us realisées et donc il n'y a eu aucun conflit <br>

### Points à améliorer
La planification des réunion n'est pas toujours claire pour tout le monde


### Conclusion

En conclusion, j'ai presque rien à dire car ce sprint s'est super bien déroulé nous avons pu avancer sur des taches techniques et sur le wiki puisque nous avions de l'avance sur le code. 
Tout le monde à bien bosser et les remarques des professeur et du client sont en général positives.

