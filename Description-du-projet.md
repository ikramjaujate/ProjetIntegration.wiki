## Objectifs et valeur ajoutée du projet
### Objectifs du projet

L’objectif de notre produit consiste à fournir une sécurité à notre client grâce à un moyen de déverrouiller une porte avec la reconnaissance faciale et d'empêcher les personnes non-autorisées à entrer.

### Valeur ajoutée

En plus de répondre au besoin de notre client, notre projet se concorde avec différents objectifs de développement durable (ODD). 
 
Tout d'abord au niveau de la santé, notre projet permet de déverrouiller une porte juste avec son visage et donc aucun contact physique, ceci est bénéfique de nos jours car le monde est en proie à une crise sanitaire mondiale, ce projet réduit donc  la transmission des virus/bactéries (par exemple la Covid-19).

## Client
Notre client est Martin Michotte, ancien étudiant de l'EPHEC en TI. Il travaille actuellement en tant que technical engineer .
 
Notre client travaille actuellement sur un projet au sein de son entreprise et, afin d'éviter tout contact physiques à cause du Covid-19, il souhaite développer un système de reconnaissance faciale qui permettrait d’ouvrir les portes automatiquement.
 
Ici, dans le but du prototype, nous nous contenterons d'une reconnaissance faciale avec une caméra qui déverrouillera un loquet. A terme, nous souhaitons  connecter cette technologie à des portes qui s’ouvriront automatiquement et qui permettront également de sécuriser certains lieux car les personnes souhaitant passer la porte seront authentifiées auparavant. 

## Utilisateurs cible
Au niveau de notre cible, nous souhaiterions toucher, dans un premier temps, les personnes se trouvant dans le domaine de la santé au sens large, aussi bien pour le personnel soignant que les bénéficiaires - les patients.<br><br>
Un exemple concret serait les personnes atteintes d’Alzheimer dans une maison de repos. Ces personnes ne sont pas toujours en pleine possession de toute leur tête, et ne savent donc pas forcément où elles sont ni où elles vont.<br>
La surveillance de ce genre de personne demande énormément d'attention.<br>
Il serait alors intéressant de pouvoir bloquer l'accès à ces personnes vulnérables pour certains endroits, et ce, simplement via des caméras qui seraient placées près des portes nécessaires. <br>
Cela permettrait de soulager l’équipe médicale d’un certains poids.<br><br>
Au delà d’encadrer ces personnes sans défense, notre produit pourrait également protéger ces dernières, en détectant des visages recherchés et en bloquant l’accès à ceux-ci, et même de prévenir les autorités nécessaires.<br>
De l'autre part, notre projet se penche également sur le personnel médical, qui permettrait de donner des droits d'accès à certains endroits à ces personnes, sans nécessité de badge - carte magnétique.<br>

## Demande du client 
Notre client souhaite obtenir une manière de déverrouiller une porte grâce à la reconnaissance faciale, il souhaite pouvoir ajouter des utilisateur via un site sur lequel il pourra également contrôler la caméra (voir qui essaye de rentrer, prendre une photo à l'instant présent, allumer/éteindre la caméra, ...).

## Description - fonctionnalités recherchées

Le projet consiste à fournir une caméra et un système de verrouillage à notre client ainsi qu'un site sur lequel il pourra se connecter ainsi qu'introduire le visage des personnes qui pourront avoir accès au lieu fermé par le verrou. 

Les utilisateurs qui auront leur visage enregistré dans la base de données pourront donc déverrouiller la porte grâce à la reconnaissance faciale, à ce moment là, une LED verte s'allumera. Pour les utilisateurs qui ne sont pas enregistrés dans la base de données, ils n'auront pas la possibilité de déverrouiller la porte, une LED rouge s'allumera.

Dans ce dernier cas, le propriétaire pourra alors voir sur le site qui a tenté de déverrouiller la porte grâce à une photo/vidéo qui aura été enregistrée.

De plus, à n'importe quel moment, le propriétaire pourra avoir un accès en direct à la caméra, l'éteindre, l'allumer, prendre une photo ou même une vidéo.

Sur le site de contrôle de la caméra, le propriétaire pourra également ajouter/supprimer les utilisateurs qui peuvent déverrouiller la porte.

## Technologies intégrées 

### Frontend : React

<details><summary>Description</summary><br>

Pour la technologie frontend, nous avons décidé d'utiliser le framework React qui est donc une bibliothèque JavaScript open-source, basée sur des composants, utilisée pour créer des interfaces ou des composants d'interface utilisateur rapides et interactifs pour les utilisateurs d'applications web et mobiles.

React va permettre nous permettre de faire des tâches plus facilement grâce au DOM virtuel et qui sont plus optimisées qu’avec le DOM classique. Cela va permettre des performances accrues de l'application. De plus, React est capable de résoudre le problème courant des moteurs de recherche qui ne lisent pas les applications à fort contenu JavaScript, ce qui est un point non négligeable pour la propulsion de notre projet sur internet.
React possède également React Native, qui va permettre de développer des applications mobiles, ce qui est dans nos objectifs. <br>
React va nous aider à gérer un panel d'états changeants et à présenter dynamiquement différentes vues à l'utilisateur en fonction des informations d'état.

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Technologies-frontend]].</h6>

</details>

### Backend : Next JS

<details><summary>Description</summary><br>

Au niveau du backend, nous allons utiliser Next JS.
Next JS est un petit framework construit au-dessus de React qui nous aide à créer des applications de manière plus rapide et plus facile, en laissant de côté la partie de configuration initiale puisque toute cette configuration est fournie par défaut et il facilite le déploiement de notre application. <br>

Next JS est inconnu à tous les membres du groupe, il va donc être un challenge pour nous.

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Technologies-backend]].</h6>

</details>

### Framework CSS : Boostrap et autres

<details><summary>Description</summary><br>

Concernant le framework css, nous ne souhaitons pas nous limiter de trop pour commencer.
Nous savons qu'il est possible de mélanger plusieurs frameworks css et c'est ce que nous risquons de faire. Pour l'instant, nous savons que nous voulons nous baser sur Bootstrap. <br>
Bootstrap est un framework de développement web gratuit et open-source. Il est conçu pour faciliter le processus de développement de sites Web réactifs et axés sur le mobile en fournissant une collection de syntaxes pour les modèles de conception. Il permet, en d’autres termes, d’aider les développeurs Web à créer des sites Web plus rapidement, car ils n'ont pas à se soucier des commandes et fonctions de base. <br>

Bootstrap a l'avantage de posséder un design responsive très puissant, ce qui est très intéressant pour nous qui souhaitons vers une Web Application.

Bootstrap étant assez limité au niveau de l'originalité, nous penserons peut être à utiliser un autre framework css si désirons pousser le design plus loin afin d'obtenir quelque chose d'unique, bien que ce soit possible également avec Bootstrap, mais il faudra alors faire un peu plus de travail.

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Technologies-frameworks-CSS]].</h6>

</details>

### Serveur web : Nginx

<details><summary>Description</summary><br>

Au niveau de la technologie du serveur web, nous désirons utiliser Nginx. <br>
Nginx est un serveur web opensource robuste et performant qui fait également office d'équilibreur de charge, de proxy inverse, de serveur proxy IMAP/POP3 et de passerelle API. Nginx est devenu l'un des serveurs Web les plus stables et les plus fiables. Nginx tire sa notoriété de sa faible utilisation des ressources, de son évolutivité et de son haut niveau de concurrence. C'est le serveur Web le plus idéal pour l'hébergement de sites Web à fort trafic. 

Etant donné que notre projet risque de générer beaucoup de trafic sur l'application, Nginx semble tout à fait correspondre à ce que nous cherchons. <br>
Il assure évidement SSL/TLS ainsi que l'authentification HTTPS, ce qui va nous être indispensable afin de protéger toutes les données personnelles. <br>
Il permet également de contribuer à un classement Google efficace étant donné qu'il augmente considérablement la vitesse du site web, ce qui est actuellement un critère de classement de Google.

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Technologies-serveurs-web]].</h6>

</details>

### Base de données : PostgresSQL

<details><summary>Description</summary><br>

En ce qui concerne la base de données, nous souhaitons premièrement nous diriger vers une base de données X. <br>
Et plus précisément, nous voulons utiliser la base de données PostgresSQL. <br>
Postgres est ?

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Technologies-base-de-donn%C3%A9es]].</h6>

</details>

### Electronique : Raspberry PI

<details><summary>Description</summary><br>

Concernant la technologie que nous allons utiliser au niveau hardware, nous souhaitons utiliser un Raspberry PI. <br>
Un Raspberry Pi est un ordinateur monocarte à bas prix, suffisamment puissant pour faciliter l'apprentissage et les tâches de base, et permet également de programmer et de compiler des programmes à exécuter sur lui. Le Raspberry Pi a été conçu comme un ordinateur à part entière, il a donc une puissance de calcul supérieure à celle des cartes Arduino.

Le Raspberry PI possède une connectivité WiFi et Ethernet intégrée à la carte, ce qui nous permettre de le connecter au réseau facilement afin de pouvoir le faire agir avec la Web Application.

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Technologies-%C3%A9lectronique]].</h6>

</details>

## Contraintes éventuelles

Dans un projet il existe toujours des contraintes, elles doivent être surmonté pour mené à bien la réalisation du projet. 

Voici une liste des différentes contraintes : 

### Frontend
> 
* Lien rapide entre l’application, le site web , le système de reconnaissance et la db (le client ne doit pas attendre 3H devant sa porte)
* Les différentes lois sur la reconnaissance faciale en fonction des pays de résidence


### Backend 
> 
* La qualité des images prise par la caméra (qualité du matériel utilisé /// solution : rendre la reconnaissance efficace sur la plus petite résolution : 16x16)
* Le stockage des vidéo/image de haute qualité (haute résolution = gros poids /// solution : image thermique ? )
* Rapidité de la reconnaissance (rapidité diminuée si on veut scanner chaque frame d’une vidéo)
* Les différentes poses de l’individu devant la caméra (précision et efficacité est modifié en fonction de la pose /// solution : base de données très complète ?)
* Usurpation de photo pour vaincre la sécurité (à l’aide d’un masque ou d’une photo /// solution : 3D scanning ou cligner les yeux pour valider la reconnaissance)
* Les variation de lumière (matin, soir, nuit, ..) 
* L’occlusion : lorsque l’individu à d’autres paramètre comme une barbe, une moustache, des accessoires, .. (La reconnaissance doit être toujours efficace même si le client change certains paramètre sur son visage)
* Les micros et macro expressions du visage 
* Les aspects du visage qui vieillissent avec le temps

 
## Solutions existantes sur le marché et différences

La reconnaissance faciale est actuellement un milieu en pleine expansion, les ordinateurs sont de plus en plus puissant et la reconnaissance faciale de plus en plus précise et efficace. 
Par exemple pour déverrouiller les téléphone, reconnaître les intrus lors de braquage,.. 
Les solutions existante sur le marché sont le plus souvent des sonnettes de portes connecté muni de la reconnaissance faciale, elles ne permettent que de désactivé l'alarme de la maison et non de l'ouvrir.
Il existe aussi des entreprise spécialisés créant des solutions personnalisées et en tout genre pour des particulier.
Et enfin des entreprise ayant la même fonctionnalité de base que notre produit.

### Les sonnettes connecté 

Affichage de la vidéo sur une application, déverouillage de l'alarme et reconnaissance de la famille via l'application google

* par google(nest aware) : 
 > https://www.tomsguide.com/us/nest-hello,review-5433.html   (the best, outdoor) 

 > https://www.tomsguide.com/us/nest-cam-iq,review-4593.html (indoor) 

 > https://support.google.com/googlenest/answer/9268625?hl=en 
* Autre marque : 
> https://www.cnet.com/reviews/tend-secure-lynx-indoor-camera-review/ 

Ici la fonctionnalité de base est le déverrouillage de l'alarme si la personne est reconnu ou encore simplement pour une question de sécurité à la maison. C'est un accessoire de plus à rajoute à la collection de vos appareil connecté 
Donc**la grande différence** de notre produit par rapport aux sonnettes connecté c'est qu'il permet l'ouverture d'une porte si vous êtes reconnu.

### Solution personnalisé  

```
> https://www.pathpartnertech.com/product/facial-recognition-technology/ 
Application en surcouche à des caméra déjà existantes 
Pour des utilisations diverses et variés
N'ouvre pas les portes mais peut servir de sécurité en plus en cas d'intrusion non autorisé
Peut-être utilisé dans les hopitaux, la rue, .. 
```

***

```
> https://www.vivotek.com/solutions/facial-recognition 
Application en surcouche à des caméra déjà existantes 
Pour des utilisations diverses et variés
N'ouvre pas les portes mais peut servir de sécurité en plus en cas d'intrusion non autorisé
Solution proposé pour les usine, campus, hopital, budling, bureaux,.. 
```
***
```
> https://www.tryopendoor.com/ 
Système de caméra qui se rajoute sur la porte et qui ouvre la porte si vous êtes reconnu 
prix : 250$ 
Application centralisée
Possibilité de rajouter des personnes dans la bdd via l'app 
```

***

```
> https://www.swiftlane.com/blog/face-recognition-door-access-control/ 
Prix : 1500$ à 10000$ par porte 
Sonnette avec caméra et écran intégré
Application qui centralise les données 
Possibilité de rajouter des personnes dans la bdd via l'app 
```
Mais nous proposons quelque chose de différent, une reconnaissance faciale qui permet de faire l'une des choses les plus simple : l'ouverture d'une porte. 
Et c'est la que nous sommes différent car pour sécurisé une porte le plus commun est de donné la clé à la personne qui en a besoin. Mais dans notre cas VOUS êtes la clé pour ouvrir ou non cette porte. Il vous suffira d'ajouter votre amis à la base de donnée de l'application et la porte ou les portes s'ouvriront à lui ! 

## Maquettes

