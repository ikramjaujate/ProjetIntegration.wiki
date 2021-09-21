### Lancer Git-flow

Pour initialiser dans le projet `git flow init`.


### Gitflow

Ce workflow utilise deux branches au lieu d'une seule branche principale `master` pour sauvegarder l'historique du projet. 
Ce workflow assigne des rôles très spécifiques aux différentes branches et définit comment et quand elles doivent interagir.
La branche principale `master` stocke l'historique , et la branche de développement `develop` sert de branche d'intégration pour les fonctionnalités. Il peut également être utile de taguer tous les commits de la branche principale master avec un numéro de version.

```shell

git branch develop
git push -u origin develop

```

Différentes conseils sont proposées, par exemple, il convient de créer une branche pour chaque fonctionnalité. Ces branches seront ensuite pushées vers le dépôt centralisé en vue d'une sauvegarde/collaboration.

En résumé, ce workflow contient :
- une branche 'develop' qui correspond à la branche 'master' du 'github-flow'
- les releases sont préparées sur une branche spécifique (fusion depuis la branche 'develop' jusqu'à ce que la release soit validée)
- lorsqu'une release est prête, elle est fusionnée sur la branche 'master'


## Schéma du workflow

![Schéma GitFlow](https://wac-cdn.atlassian.com/dam/jcr:8f00f1a4-ef2d-498a-a2c6-8020bb97902f/03%20Release%20branches.svg?cdnVersion=1813)

Source du Gitflow: https://www.atlassian.com/fr/git/tutorials/comparing-workflows/gitflow-workflow