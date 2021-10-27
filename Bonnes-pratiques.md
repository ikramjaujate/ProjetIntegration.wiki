## Langue d'écriture

Nous avons choisi d'écrire notre code en Anglais que ce soit pour le nommage des variables, les commits et les fonctions afin de garder une cohérence entre nous et lors de la relecture ou vérification de code d'un tiers. Exception faite pour les données qui sont affichées dans le site car notre client souhaite avoir un site en français.

## Nommage global

Que ce soit pour le nommage des variables, fonctions, fichiers js, etc..., nous devons chacun utiliser des noms clairs et précis qui permettent de rapidement comprendre l'utilisation de ceux-ci (tout en restant concis).
Toutes nos variables et fonctions seront écrites en camelCase

## Nommage des API + Doc

Nous utiliserons :
* kebab-case pour l'url de l'API
* camelCase pour les paramètres de l'API
* Un nommage explicite de l'API ( obtenir tous les utilisateurs d'une table => "GET /users" ET PAS "GET /get-all-users")

De plus chaque API aura sa doc dans le code et dans le wiki. Il faudra y préciser son auteur, son rôle, ses paramètres éventuels (PRE) et ses retours éventuel (POST) sous la forme appropriée de la documentation pour le backend.

## Doc des fonctions

Chaque fonction que nous utilisons devra posséder une DOC écrite au dessus de celle-ci reprenant son auteur et son rôle.


## Linter

Nous avons décidé d'utiliser le linter ESLint compatible avec VS. C'est le linter le plus populaire pour Javascript et il est personnalisable afin que l'on puisse l'adapter aux conventions de codage de React et de Node.js.
Ce linter sera également ajouté dans le gitflow de notre groupe afin que chaque merge dans la branche "develop" fasse l'objet d'une vérification par notre linter et applique lui même ses modifications si il y a lieu d'être.

## Commentaires

Nous avons trouvé qu'il serait préférable de mettre quelques commentaires, sans surcharger le code, afin d'expliquer en majeure partie le fonctionnement de notre code, afin qu'un relecteur sache comprendre par lui-même le code de l'auteur du code