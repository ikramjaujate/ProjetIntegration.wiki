## Répartition des tests

Pour la réalisation des tests, nous avons décidé de se répartir et d'effectuer chacun un type spécifique de test : 
 
- **Tests unitaires** : Clémentine, Cécile, Alexandre et Ikram
- **Tests d'intégration** : Clémentine, Ikram, Corentin et Aurélien
- **Tests end-to-end** : Corentin, Julie, Ikram

## Tests unitaires
 
Tout d'abord le test unitaire est le premier test à effectuer sur son produit car il va tester séparément chaque "portion"(ou unité). Ainsi il sera possible de détecter les petites erreurs locales et il est important que chaque unité soit testée en profondeur. Pour réaliser les différents tests sur ces unités , on y définit des valeurs d'entrée et de sortie du test et si les valeurs prévues ne sont pas les mêmes que celles qu'on reçoit l'erreur est détectée ainsi nous pouvons la corrigé. Et donc via le test unitaire, on s'assure que l'unité testée répond aux spécifications fonctionnelles et qu'elle fonctionne correctement en toute circonstance.
  
Comme prévu, nous avons établi des test unitaire afin de vérifier le bon fonctionnement de chaque partie de notre application WEB. 
Pour cela nous avons choisi d'utiliser le framework de testing "[jest](https://jestjs.io/)" car il est parfait pour tester des component de React. Avec **Jest** il est facile de lancer une batterie de test en même temps et d'avoir une vue d'ensemble sur les résultats. En plus la documentation est très complète, claire et puisque beaucoup de gens l'utilisent il est facile de trouver des solutions aux problèmes rencontrés durant l'implémentation des tests.
 
De plus, nous avons décidé d'uiliser un deuxième framework de testing sous javascript en complémentation a Jest :  [Enzyme] (https://enzymejs.github.io/enzyme/). <br> **Enzyme** est un framework de testing plus utilitaire, il permet d'apporter des facilité dans le testing des component React. Cet API est intuitive, flexible et permet surtout de simuler des appels JQuery ou à la dom.<br>
Pour l'installation des deux framework de test, ce fut assez simple puisque nous avions du installer les fichiers correspondant aux framework avec deux commandes d'installation npm  : 

`npm install --save-dev jest` & `npm i --save-dev enzyme enzyme-adapter-react-16` 

Et il faut ensuite [importer](https://github.com/ikramjaujate/ProjetIntegration/wiki/Testing/_edit#voici-un-exemple-type-dimportation-pour-nos-tests-unitaire-) les données installées dans chaque fichier de test unitaire. 

### Voici un exemple type d'importation pour nos tests unitaire : 
 
![Configuration type d'un fichier de test unitaire](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/configUnitTest.png)

Avec la commande `import { shallow } from 'enzyme'` nous utilisons le rendu "shallow" afin de créer une snapshot du component à tester. Cela permetra d'avoir une copie instantannée du component et ainsi d'isoler le component de son enfant. <br>
Grâce à cette isolation, les tests sont protégés contre les changements ou les bugs venant du component enfant. <br>

_La synthaxe de tous nos fichiers de test unitaire est définie ainsi : `component.test.js`_

### Et enfin voici un exemple des les résultats obtenu pour nos 5 fichiers de test unitaire en utilisant **Jest** combiné à **Enzyme** : 

![Résultats des tests unitaire](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/resultatUnitTest.png)

Vous pouvez voir ci-dessus que tout nos tests sont passées sans problèmes. <br>
En seulement 5 secondes, 50 tests ont été réalisés et réparti sur 6 fichiers différents.

### Pour finir voici le code coverage des différents fichiers que nous avons testé : 

![test coverage](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/unitTestCoverage.png)

Vous pouvez voir ci-dessus que nous avons un code coverage se rapprochant des 100% sur les fichiers testés. <br>
Et donc notre code est bel et bien testé, fonctionnel et proche de la perfection.


_Qu'avez-vous réalisé comme tests ? Quand ? De Quel type ? Quel code coverage est obtenu?_

## Tests d'intégration

### Description
L'intégration a pour but de valider le fait que toutes les parties développées indépendamment fonctionnent bien ensemble. Ils surviennent donc après les tests unitaires et permettent de découvrir des erreurs non détectées auparavant. Dans notre cas nous avons donc appliqués nos tests d'intégration sur nos APIs.

Nous avons ainsi testé les différentes méthodes (POST, GET et PUT) sur une base de données tests afin que notre base de données officielles reste inchangée.

Ces tests ont été réalisés avec Mocha et Chai. Mocha est un framework de testing en javascript et qui tourne sous Node.js
. Il test de manière asynchrone et flexible.


Chai est une libraire pour Node.js également et qui permet de faire des affirmations sur les tests.
![Chai_assert](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Chai.png)

Avec ces deux libraires, nous pouvons désormais choisir quel route de l'API tester, donner une description sur le test afin de suivre nos tests en console et enfin déterminer les affirmations que l'on devrait obtenir (ou non). IL est également possible de faire passer un JSON en paramètre afin de simuler une interaction sur le site web.

### Installation
 
Pour l'installation des librairies, il suffit de faire les commandes 
`npm install chai` et 
`npm install mocha`

### Écriture des tests

Voici un test d'intégration classique sur une route de l'API en méthode PUT.
![test](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/integration_test.png)
* _Describe_ permet de préciser la route et la méthode
* _it_ permet de donner un nom à notre test et de lui passer un JSON en paramètres
* _chai.request(server)_ va permettre la connexion à notre backend
* _.end_ permettra de mettre nos affirmations qui permettront de vérifier nos attentes

### Testing

Lorsque tous nos tests ont été realisés, nous pouvons vérifier si ils passent correctement avec la commande 
`npm run test`

Voici un de nos résultats obtenu ;

![testing result](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/testing_i.png)

On constate que nos 20 tests sont passés et on voit également l'exemple de l'un deux en console, avec la route testée, son titre et si il est validé ou non.

## Test end-to-end

L'objectif avec ces tests est de vérifier le fonctionnement d'une fonctionnalité entière du point de vue de l'utilisateur. C'est le type de test le plus difficile à mettre en place, on le réserve généralement pour vérifier des parcours critiques de l'application comme l'authentification ou l'achat en ligne. <br></br>
Pour réaliser ces tests-ci, nous avons décidé d'utiliser Cypress, ce framework est très pratique à utiliser et facile à lancer. Nous avons réalisé au total **9** tests.

Nous avons donc réaliser une suite de tests qui simule : 
- L'accès à l'application web (connexion)
- Les différents composants des pages (titres & composants react)
- L'ajout d'utilisateur (et la gestion des erreurs : ajouter un utilisateur qui existe déjà, ajouter un utilisateur sans grade sélectionné)
- La modification d'un grade

