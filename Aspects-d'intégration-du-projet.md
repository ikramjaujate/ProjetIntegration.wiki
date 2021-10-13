## Application Web avec base de données

Pour notre projet, une application web sera fournie à notre client afin que ce dernier puisse gérer les membres et caméras de son entreprise. Sur cette application web, nous pouvons retrouver différentes fonctionnalités telles que l'ajout/suppression d'un membre, la création de grades, l'accès en live au flux vidéo, ... 
 
Les données des utilisateurs se trouveront dans une base de données sécurisée. On y retrouvera les différents membres, les grades, les différentes caméras, ... 
 
Pour l'application web nous avons décidé d'utiliser React, Bootstrap, Node.js, Postgres, ... Les descriptions de nos choix de technologies se situent [ici](https://github.com/ikramjaujate/ProjetIntegration/wiki/Choix-des-technologies-int%C3%A9gr%C3%A9es).

## Infrastructure réseaux

Afin de faire communiquer notre application web, le Raspberry et la base de données entre eux, nous aurons besoin d'une infra réseaux spécifique.
Le Raspberry sera connecté sur le réseau local qui communiquera via Internet avec une base de données et un serveur web distant, situés sur un VPS accessible en SSH.

## Analyse de sécurité et la mise en place de contre-mesures ad-hoc

Concernant la sécurité ;
* Notre base de données stockera le mot de passe de l'administrateur et de la secrétaire en crypté.
* Le port ouvert de la base de données ne sera pas le port par défaut afin d'éviter les attaques de masses sans cible spécifique (sur le port 8080).
* Les informations de connexion à la base de données et le choix de port seront mis dans le fichier de configuration du serveur via des variables qui seront définies dans un fichier .env et qui sera ajouter dans le .gitignore afin de ne pas être publié sur le Github en ligne.
* Le Raspberry se verra implémenter un Pare-Feu afin d'éviter les attaques sur celui-ci.
* Notre VPS se verra également implémenter un système de sécurité 
* Les photos stockées des utilisateurs seront cryptées afin que toutes personnes mal intentionnées tombant sur celles-ci ne puissent pas en voir le contenu et le dossier contenant ces photos se verra restreindre par des accès stricts.
* La base de données se verra attribuées un utilisateur admin afin d'en limiter son accès aux personnes qui n'ont pas ce rôle.

Une analyse approfondie de la sécurité est disponible [ici](https://github.com/ikramjaujate/ProjetIntegration/wiki/Analyse-des-aspects-de-s%C3%A9curit%C3%A9).

## Méthodologie 

Durant tout le déroulement de ce projet, notre équipe va suivre la méthodologie Scrum. En effet, nous aurons 5 sprints de 2 semaines pour réaliser notre projet. Pour chaque sprint, un nouveau Scrum Master sera choisi. 

## Electronique

Pour la réalisation de notre projet, nous utiliserons une caméra qui sera liée à un Raspberri Pi. Ce dernier nous permettra d'activer le déverrouillage/verrouillage de la porte. Nous utilisons également la librairie OpenCV qui permet la reconnaissance faciale.