(28) Etant donné que je suis un administrateur, je souhaite reçevoir une notification sur mon smarphone lorsqu'un membre essaye d'accèder a une porte ou il est non autorisé.
Je souhaite également recevoir une notification sur l'application web me permettant de prévenir le personnel par SMS indiquant une menace potentielle

# Critère de validation 
- réception d'un SMS
- réception d'une notification sur l'application web
- Il est possible de prévenir tout le personnel en cliquant sur la notification 


# Exemple générique :

En tant qu'   **un membre essaye d'accèder a une porte ou il n'est pas autorisé**

Je veux          **reçevoir une notification**

Afin de          ** savoir qui essaye de rentrer**


## Scénario 1 : Un membre a le droit de rentrer

Etant donné que **le membre a le droit de rentrer**

Lorsque **il passe devant la caméra**

Alors **la porte s'ouvre**


## Scénario 2 : Un membre n'a pas le droit de rentrer

Etant donné que **le membre n'a pas le droit de rentrer**

Lorsque **il passe devant la caméra**

Alors **la porte ne s'ouvrepas et une notification est envoyée à l'administrateur**

## Scénario 3 : L'administrateur clique sur la notification

Etant donné que **le membre n'a pas le droit de rentrer**

Lorsque **l'administrateur clique sur la notification**

Alors **Tout le personnel reçoit un SMS d'alerte**

# Critères de validation 

* Un sms est envoyé a l'administrateur
* Une notification est envoyée sur l'application web
* La notification permet de prévenir le personnel par sms d'une menace potentielle

# Responsable

Le responsable de cette tache est Corentin. 

La personne en charge de la valider est xxxxxxxxx

Durée : 12 H


# Maquette

https://github.com/ikramjaujate/ProjetIntegration/wiki/Maquette#accueil