### 28. En tant qu’administrateur, je souhaite recevoir une notification si une reconnaissance faciale ne donne pas de résultat afin d'être alerté si quelqu'un tente de rentrer chez moi.

## 🙋🏽‍♀️ Responsable

Le responsable de cette tache est **Corentin Dallenogare**. <br/>
La personne en charge de la valider est **François Charlier**.<br/>

## ⏰ Durées
Durée estimée par le responsable : **8 heures** <br>
Durée estimée par le responsable et le vérificateur : **12 heures**<br/>

## 📃 Description
> Etant donné que je suis un administrateur, je souhaite recevoir une notification sur mon smartphone lorsqu'un membre essaye d'accéder a une porte ou il est non autorisé.
Je souhaite également recevoir une notification sur l'application web me permettant de prévenir le personnel par SMS indiquant une menace potentielle

## 👥 Définition des utilisateurs

- **membre autorisé** : Personne ayant accès a une porte définie

- **membre non autorisé** : Personne n'ayant pas accès a une porte définie

- **Administrateur** : Utilisateur en charge de la gestion des portes du bâtiment


## 📌 Preconditions :

- La reconnaissance et l'ouverture des porte doit être mise en place
- La page `Accueil` doit exister


## 📷 Exemple générique

En tant qu'   **un membre essaye d'accéder a une porte ou il n'est pas autorisé**<br/>
Je veux          **recevoir une notification**<br/>
Afin de          ** savoir qui essaye de rentrer**<br/>


### Scénario 1 : Un membre a le droit de rentrer

Etant donné que **le membre a le droit de rentrer**<br/>
Lorsque **il passe devant la caméra**<br/>
Alors **la porte s'ouvre**


### Scénario 2 : Un membre n'a pas le droit de rentrer

Etant donné que **le membre n'a pas le droit de rentrer**<br/>
Lorsque **il passe devant la caméra**<br/>
Alors **la porte ne s'ouvre pas et une notification est envoyée à l'administrateur**

### Scénario 3 : L'administrateur clique sur la notification

Etant donné que **le membre n'a pas le droit de rentrer**<br/>
Lorsque **l'administrateur clique sur la notification**<br/>
Alors **Tout le personnel reçoit un SMS d'alerte**

## 🔓 Critères de validation 

- [ ]  En tant qu'administrateur, je m’attends a recevoir un sms lorsqu'un membre non autorisé essaye de rentrer
- [ ]  En tant qu'administrateur, je m’attends a recevoir une notification sur l'application web lorsqu'un membre non autorisé essaye de rentrer
- [ ]  En tant qu'administrateur, je m’attends a pouvoir supprimer une notification sur l'application web
- [ ]  En tant qu'administrateur, je peux cliquer sur la notification afin de prévenir le personnel par sms d'une menace potentielle

## 🛠 Tâches techniques 
* Disposer d'un service d'envoi de SMS
* Implémenter L'API 


## 🖼 Maquette

La notification est présente en bas à droite de l'écran
![maquette](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Accueil2.png?raw=true)