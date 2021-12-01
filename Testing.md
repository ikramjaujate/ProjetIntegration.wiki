Nous avons réaliser 3 séries de tests : 

## Tests unitaires
 
Comme prévu, nous avons établi des test unitaire afin de vérifier le bon fonctionnement de chaque partie de notre application WEB. 
Pour cela nous avons choisi d'utiliser le framework de testing "[jest](https://jestjs.io/)" car il est parfait pour tester des component de React. Avec **Jest** il est facile de lancer tout les tests réaliser en même temps et d'avoir une vue d'ensemble sur les résultats. En plus la documentation est très complète, claire et puisque beaucoup de gens l'utilisent il est facile de trouver des solutions aux problèmes recontrés durant l'implémentation des tests.

De plus, nous avons décidé d'uiliser un deuxième framework de testing sous javascript en complémentation a Jest :  [Enzyme] (https://enzymejs.github.io/enzyme/). <br> **Enzyme** est un framework de testing plus utilitaire, il permet d'apporter des facilité dans le testing des component React. Cet API est intuitive, flexible et permet surtout de simuler des appels JQuery ou à la dom.
Pour l'installation des deux framework de test, ce fut assez simple puisque nous avions du installer les fichiers correspondant aux framework avec deux commandes d'installation npm  : 

`npm install --save-dev jest` & `npm i --save-dev enzyme enzyme-adapter-react-16` 

Et ensuite importer les données installées dans chaque fichier de test unitaire. 
### Voici un exemple type d'importation pour nos tests unitaire : 
 
![Configuration type d'un fichier de test unitaire](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/configUnitTest.png)

Avec la commande `import { shallow } from 'enzyme'` nous utilisons le rendu "shallow" afin de créer une snapshot du component à tester. Cela permetra d'avoir une copie instantannée du component et ainsi d'isoler le component de son enfant. Grâce à cette isolation, les tests sont protégés contre les changements ou les bugs venant du component enfant.
La synthaxe de tout nos fichiers de test unitaire est définie ainsi : `component.test.js`

### Et enfin voici un exemple des les résultats obtenu pour nos 5 fichiers de test unitaire en utilisant **Jest** combiné à **Enzyme** : 

![Résultats des tests unitaire](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/resultatUnitTest.png)

### Pour finir voici le code coverage des différents fichiers que nous avons testé : 

![test coverage](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/unitTestCoverage.png)



_Qu'avez-vous réalisé comme tests ? Quand ? De Quel type ? Quel code coverage est obtenu?_

## Tests d'intégration



## Test end-to-end