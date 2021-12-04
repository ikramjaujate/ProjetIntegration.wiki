Nous avons réaliser 3 séries de tests : 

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



## Test end-to-end