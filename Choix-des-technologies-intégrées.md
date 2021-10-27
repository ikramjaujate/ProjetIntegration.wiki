# Technologies intégrées 

## Frontend : [[React|]]

Pour la technologie frontend, nous avons décidé d'utiliser React qui est donc une bibliothèque JavaScript open-source, basée sur des composants, utilisée pour créer des interfaces ou des composants d'interface utilisateur rapides et interactifs pour les utilisateurs d'applications web et mobiles.

React va nous permettre de faire des tâches plus facilement grâce au DOM virtuel et qui sont plus optimisées qu’avec le DOM classique. Cela va permettre d'améliorer la performance de l'application, étant donné qu'un DOM virtuel est mis à jour plus rapidement qu'un DOM réel. <br>
De plus, React a été créé dans l'objectif de créer des composants pour les applications web. Notre objectif étant de déployer notre produit en tant qu'application web, React semble donc se prêter aux conditions. <br>
React utilise un flux de données unidirectionnel (=les données parentales ne peuvent pas être affectées par des changements dans les éléments enfants), ce qui permet du coup un débogage plus rapide, puisque on identifie plus rapidement l'emplacement exact de l'erreur. <br>
Et pour finir, la plupart du groupe connait déjà le framework React, ce qui nous permet donc de partir sur un terrain connu.

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Technologies-frontend]].</h6>


## Backend : [[Node.js|]]

Au niveau du backend, nous allons utiliser Node.js. Node.js, est un environnement d'exécution pour la couche serveur (côté serveur) basé sur JavaScript. Il est open source et multiplateforme permettant de créer des applications rapides et évolutives côté serveur et réseau. Il fonctionne avec le moteur d'exécution JavaScript V8 et utilise une architecture d'E/S non bloquante et pilotée par les événements, ce qui le rend efficace et adapté aux applications en temps réel.

Node.js est idéal pour gérer les applications à fort trafic d'utilisateurs et d'événements, ce qui correspond donc à notre projet étant donné que l'application prévoit d'avoir pas mal de trafic. <br>
Node.js permet un développement multiplateforme qui est axé sur tous les types d'appareils et de plateformes d'OS (iOS, Android, desktop et web). Le code est réutilisable et entièrement compatible avec tous les principaux systèmes d'exploitation, notamment Linux, Windows, ainsi que macOS, ce qui va nous permettre de rendre notre Web Application accessible depuis toutes les plateformes.
 
Node.Js a pour avantage d’être rapide et léger. Un autre de ses principaux avantages est la prise en charge du multithreading qui permet de lancer des tâches en arrière-plan, gérer des flux d’entrée simultanés ou encore de gérer une interface utilisateur et bien plus encore. Ce sont les raisons pour lesquelles nous avons décidé d'utiliser Node.Js, avec le flux vidéo, l'enregistrement des nouveaux profiles, des photos et captures vidéos ainsi que la reconnaissance faciale, nous constatons qu'une technologie rapide est nécessaire (multithreading).

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Technologies-backend]].</h6>


## Base de données : [[SQL - PostgreSQL|]]

Notre choix au niveau de la base de données s'est porté sur du SQL, car celui-ci semble plus adapté à notre projet.
D'une première part car, dans une base de données SQL, les données sont structurées et que leurs relations sont fondamentales. Cela va donc être notre cas, étant donné qu'un membre possédera un grade, et que ce grade possèdera des permissions pour chacune des caméras existantes. Nous aurons donc besoin de créer des relations entre ces différentes tables. <br>
De plus, nos données peuvent tout à fait changer avec le temps, lorsqu'on modifie des utilisateurs, des grades, des caméras, ou encore des informations personnelles, et cela qui est contraire aux bases de données NoSQL, où les données ne sont pas structurées ou changent avec le temps. <br>
Nous prévoyons également de faire pas mal d'écriture dans la base de données, or le NoSQL est plus adapté pour des applications qui effectue plus de lecture que d'écriture, ce qui n'est donc pas notre cas. <br>
Et enfin, le SQL permet de faire des recherches complexes sur les tables, ce qui nous aidera certainement durant notre projet.

A présent que nous partons sur une base de données SQL, il nous faut choisir une base de données. Notre choix s'est porté sur PostgreSQL, tout simplement car il jouit d'une solide réputation en matière de fiabilité, de robustesse des fonctionnalités et de performances.

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Sources#sources-base-de-donn%C3%A9es]].</h6>


## Framework CSS : [[Boostrap et autres|]]

Concernant le framework css, nous ne souhaitons pas nous limiter de trop pour commencer.
Nous savons qu'il est possible de mélanger plusieurs frameworks css et c'est ce que nous risquons de faire. Pour l'instant, nous savons que nous voulons nous baser sur Bootstrap. <br>
Bootstrap est un framework de développement web gratuit et open-source. Il est conçu pour faciliter le processus de développement de sites Web réactifs et axés sur le mobile en fournissant une collection de syntaxes pour les modèles de conception. Il permet, en d’autres termes, d’aider les développeurs Web à créer des sites Web plus rapidement, car ils n'ont pas à se soucier des commandes et fonctions de base. <br>

Bootstrap a l'avantage de posséder un design responsive très puissant, ce qui est très intéressant pour nous qui souhaitons nous diriger vers une Web Application. <br>
De plus, Bootstrap est compatible avec la majorité des navigateurs modernes sur les écrans des smartphones, des tablettes et ordinateurs, et offre un rendu net des pages web qui l’intègrent quel qu’en soit le système d’exploitation qu’utilise le terminal qui accède ces pages. Cela va donc nous aider dans notre objectif de rendre notre Web App accessible depuis n'importe quelle plateforme. <br>
Bootstrap étant assez limité au niveau de l'originalité, nous penserons peut être à utiliser un autre framework CSS si nous désirons pousser le design plus loin, afin d'obtenir quelque chose d'unique. Bien que ce soit également faisable avec Bootstrap, il faudra alors fournir un peu plus de travail en rajoutant nous-mêmes quelques lignes de code CSS.

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Technologies-frameworks-CSS]].</h6>


## Serveur web : [[Nginx|]]

Au niveau de la technologie du serveur web, nous désirons utiliser Nginx. <br>
Nginx est un serveur web opensource robuste et performant qui fait également office d'équilibreur de charge, de proxy inverse, de serveur proxy IMAP/POP3 et de passerelle API. Nginx est devenu l'un des serveurs Web les plus stables et les plus fiables. Nginx tire sa notoriété de sa faible utilisation des ressources, de son évolutivité et de son haut niveau de concurrence. C'est le serveur Web le plus idéal pour l'hébergement de sites Web à fort trafic. 

Dans un premier temps, étant donné que notre projet risque de générer beaucoup de trafic sur l'application, Nginx semble tout à fait correspondre à ce que nous cherchons. <br>
De plus, il assure évidement SSL/TLS ainsi que l'authentification HTTPS, ce qui va nous être indispensable afin de protéger toutes les données qui voyageront. <br>
Nginx permet une faible utilisation des ressources, étant donné qu'il peut gérer jusqu'à 500 000 demandes par seconde avec une faible utilisation du processeur. Cela est tout à fait bénéfique pour nous étant donné que le flux vidéo retransmis en live que nous prévoyons de mettre en place risque de demander des ressources. <br>
Et pour finir, Nginx est open-source, avantage non-négligeable au vu de nos moyens actuels.

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Technologies-serveurs-web]].</h6>


## Electronique : [[Raspberry PI|]]

Concernant la technologie que nous allons utiliser au niveau hardware, nous souhaitons utiliser un Raspberry PI. <br>
Un Raspberry Pi est un ordinateur monocarte à bas prix, suffisamment puissant pour faciliter l'apprentissage et les tâches de base, et permet également de programmer et de compiler des programmes à exécuter sur lui. Le Raspberry Pi a été conçu comme un ordinateur à part entière, il a donc une puissance de calcul supérieure à celle des cartes Arduino.

Le Raspberry PI possède une connectivité WiFi et Ethernet intégrée à la carte, ce qui nous permettre de le connecter au réseau facilement afin de pouvoir le faire agir avec la Web Application.

<h6>Il est possible de retrouver les sources ainsi que plus d'informations sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Technologies-%C3%A9lectronique]].</h6>

 