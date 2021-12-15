
### En tant qu'administrateur, je souhaite pouvoir modifier et/ou supprimer les données d’un membre afin de garder ses données à jour. 


## 🙋🏽‍♀️ Responsable

Le responsable de cette tache est **Ikram Jaujate** <br/>
Personne en charge de la vérification : **Mathis Dory**<br/>

## ⏰ Durées
Durée estimée par le responsable : **5 heures** <br>
Durée estimée par le responsable et le vérificateur : **10 heures**<br/>

## 📃 Déscription

> L’administrateur peut modifier les données relatives à un membre tel que son garde, son identité et la suppression de ces photos.


## 👥 Définition des utilisateurs

- **Personne** : toute personne n'étant pas enregistré dans le système et qui, par conséquent, n'a `aucun accès`.

- **Utilisateur** : par défault, un utilisateur normal est bien enregistré dans le système et qui possède un `certain grade` et qui, grâce à ce dernier, il a des `accès spécifiques`.

- **Administrateur** : un utilisateur ayant `tous les droits` sur tous les utilisateur du batiment. Il peut ajouter des nouveaux utilisateur, changer le grade des utilisateurs et supprimer.


## 📌 Preconditions :


- **Technical:**
  
  - La table ` User` doit exister dans la DB.
  - La table `Grades` doit exister dans la DB.
  - La table `Photo` doit exister dans la DB.

- **Logique:**
  - Pour pouvoir accéder à cette fonctionnalité, la page `Membres` doit exister auparavant.
  - L'utilisateur doit exister et avoir un grade.
  - Implémenter un mode `éditer` representé par un ✏️ dans la carte de l'utilisateur. 
 
## 🔓 Critères de validation 

- [X] En tant qu'administrateur, je m’attends à ce que lorsque je clique sur une carte d'un utilisateur, un pop-up s'affiche avec toutes les infos sur ce dernier.
- [X] En tant qu'administrateur, je m’attends à ce que lorsque je clique sur l'icône ✏️ à côté du grade de l'utilisateur choisi, je puisse choisir un autre grade afin de mettre les données à jour.
- [X] En tant qu'administrateur, je m’attends à ce que lorsque je clique sur l'icône ✏️ à côté le nom de l'utilisateur choisi, je puisse attribuer un nouveau nom à ce dernier afin de maintenir les données à jour.
- [X] En tant qu'administrateur, je m’attends à ce que lorsque je clique sur le bouton ayant les nombres de photo dans la carte de l'utilisateur, je puisse voir toutes les photos lui appartenant.
- [X] En tant qu'administrateur, je m’attends à pouvoir supprimer des photos de l'utilisateur.


#### ℹ️ Informations supplémentaires

- [X] Le visuel est proche de la maquette
- [X] La page est basée sur la même template que les autres

## 📷 Exemple générique
En tant qu’administrateur, 
je souhaite pouvoir modifier et/ou supprimer les données d’un utilisateur afin d’éviter qu'une personne ait accès à une zone interdite. 

## 🎥 Différents scénarios
> <u>Scénario 1</u> : L’utilisateur clique sur un membre<br/>
Étant donné un **membre existe**<br/>
Lorsque l’administrateur **appuie sur le membre**<br/>
Alors **un pop-up s'ouvre ayant tout le détail sur le membre**<br/>

> <u>Scénario 2</u> : L’utilisateur n'a plus le bon grade<br/>
Étant donné un **utilisateur qui n’a plus le bon grade**<br/>
Lorsque l’administrateur **appuie sur modifier le grade**<br/>
Et que, après modification, **il appuie sur le bouton valider**<br/>
Alors **un message de validation s’afficher en haut à droite de la page**<br/>
Et l’utilisateur **n’a plus les permissions qu’avant**<br/>
Et **les données sont enregistrées dans la DB**

> <u>Scénario 3</u> : L’utilisateur change de nom/prénom<br/>
Étant donnée un **utilisateur qui a changé de nom**<br/>
Lorsque l’administrateur **appuie sur modifier le nom**<br/>
Et que, après modification, **il appuie sur le bouton valider**<br/>
Alors **un message de validation s’afficher en haut à droite de la page**<br/>
Et **les nouvelles données sont enregistrées dans la DB**<br/>

> <u>Scénario 4</u> : L’utilisateur n'a pas de photo<br/>
Étant donné un **membre n'ayant pas de photo**<br/>
Lorsque l’administrateur **appuie le membre**<br/>
Et que, celui-ci, **n'a pas de photo**<br/>
Alors **une photo d'une personne vide sera affichée**<br/>

> <u>Scénario 5</u> : Toutes les données sont valides<br/>
Etant donné que **les données sont valides**<br/>
Lorsque **l’administrateur appuie sur valider**<br/>
Alors **un message de validation s'affiche en haut à droite de la page**<br/>
Et **les données sont enregistrées dans la DB**<br/>

> <u>Scénario 6</u> :Les données sont invalides ou vides<br/>
Etant donné que **Les données sont invalide ou vides**<br/>
Lorsque **le administrateur appuie sur envoyer**<br/>
Alors **un message d'erreur s'affiche en haut à gauche de la page**<br/>
Et **les données ne sont pas enregistrées dans la DB**<br/>


## 🖼 Maquette

### Modification des données d'un utilisateur

Dans cette maquette, vous pouvez voir que nous avons des employés/personnels qui travailleraient dans le bâtiment. Nous constatons également qu'il existe différentes couleurs et que chaque couleur représente un grade.

Exemple de **grades possibles** dans la maquette : 
🔵 ` Bénéficiaire` 
🪀 ` Directeur` 
👛 ` Personnel` 

![](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Membre2.png)

> #### ⚠️ **La couleur des grades est à définir lors de la création de ces derniers !**

<br/>

Lorsque vous sélectionnez un employé, une fenêtre pop-up s'ouvre avec le profil de l'employé. Nous pouvons voir qu'il contient : 
- un champ `Nom`
- une `Photo`
- un `Grade` (représenté par la couleur).

Si nous souhaitons modifier l'un de ces éléments, nous devons cliquer sur le **crayon** correspondant au **champ** que nous voulons modifier.

![](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Membre3.png)

> #### ⚠️ **Si lors d'une modification, un message d'erreur s'affiche en haut à droite de l'écran, cela veut dire que le changement n'a pas été réalisé !**


## 📤 API

### Obtention des données d'un utilisateur

Quand l'administrateur clique sur la carte de l'utilisateur à modifier, une requête GET est envoyée afin de récupérer les informations nécessaires sur celui-ci. <br/>

```
method  : GET
url     : /api/membre/:id
```

Récupération de toutes les informations personnelles de l'utilisateur ayant l'id `X` tel que: `photo`, `nom`, `prénom` et `grade`. 
> ⏲ En attendant les données, un spinner est affiché.

✅ Si la requête est correcte, alors les données seront affichés dans le pop-up.<br/>
❌ Si la requête est erronée, alors un [[message d'erreur|]] sera affiché en haut à droite de l'écran.

### Modification des données d'un utilisateur

Une fois les données concernant l'utilisateur sont bien reçues, l'administrateur pourra, alors, commencer les modifications éventuelles.

Dans le cas ou l'utilisateur souhaite modifié, par exemple, le nom de l'utilisateur, il cliquera sur le ✏️ située à droite de celui-ci.<br/>

```
method  : PUT
url     : /api/membre/:id/name
```
> ⚠️ Le paramètres pouvant être modifier sont : `Nom`, `Photo`, `Grade`.

La requête vérifiera si le nom est valide et s'il s'est bien modifié dans la base de données. <br/>
> ⏲ En attendant les données, un spinner est affiché.

✅ Si la requête est correcte, alors les nouvelles données seront affichés dans le pop-up et un message de validation sera affiché en haut à droite de la page<br/>
❌ Si la requête est erronée, la nouvelle donnée ne sera pas ajoutée dans la base de données et un [[message d'erreur|]] sera affiché en haut à droite de l'écran.

### Suppression d'un utilisateur

Si l'administrateur soit éliminer définitivement un utilisateur, il doit cliquer sur l'icône 🗑 situé dans la carte de ce dernier.

```
method  : DELETE
url     : /api/membre/:id
```

La requête recherchera l'id de l'utilisateur dans la base de données. <br/>
> ⏲ En attendant les données, un spinner est affiché.

✅ Si la requête est correcte, l'utilisateur ainsi que toutes les données en lien avec ce dernier seront éliminés définitivement de la base de donnée et un message de validation sera affiché en haut à droite de la page<br/>
❌ Si la requête est erronée, l'utilisateur ne sera pas supprimé dans la base de données et un [[message d'erreur|]] sera affiché en haut à droite de l'écran.


⚠️ **Les routes API sont susceptibles d'être modifiées au cours de l'implémentation du projet. Vous trouverez la documentation complète** [ici](https://github.com/ikramjaujate/ProjetIntegration/wiki/Description-de-l'API) 
