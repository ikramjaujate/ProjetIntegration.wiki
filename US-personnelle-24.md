## US 25
En tant qu'utilisateur, je souhaite pouvoir modifier et/ou supprimer les données d’un utilisateur. 

### 📃 Description

> L’administrateur peut modifier le grade de cette personne afin d'éviter que cette dernière puisse passer par des endroits non autorisés.  Il peut également mettre à jour les photos d’identité ainsi que le nom si nécessaire.
De plus, l'administrateur peut également supprimer ce dernier s'il ne fait plus partie de l'équipe ou n'a plus accès au bâtiment.

## 📌 Preconditions :
----
 --- 

- **Technical:**
  
  - La table ` User` doit exister dans la DB.
  - La table `Grades` doit exister dans la DB.

- **Logique:**
  - Pour pouvoir accéder à cette fonctionnalité, la page “Communauté” doit exister auparavant.
  - L'utilisateur doit exister et avoir un grade.
 
## 🔓 Critère de validation 

- Carte utilisateur
- Champ ` Nom, prénom` 
- Champ ` Photo` 
- Champ ` Grade` 
- Bouton ` Valider` 


### Exemple générique
En tant qu’administrateur, 
je souhaite pouvoir modifier et/ou supprimer les données d’un utilisateur afin d’éviter que une personne ait accès à une zone interdite. 

### 🎥 Différents scénarios
> <u>Scénario 1</u> : L’utilisateur modifie son grade<br/>
Étant donné un **utilisateur qui n’a plus le bon grade**<br/>
Lorsque l’administrateur **appuie sur modifier le grade**<br/>
Et que, après modification, **il appuie sur le bouton valider**<br/>
Alors **un message de validation s’afficher en haut à droite de la page**<br/>
Et l’utilisateur **n’a plus les permissions qu’avant**<br/>
Et **les données sont enregistrés dans la DB**


> <u>Scénario 2</u> : L’utilisateur change de nom/prénom<br/>
Étant donnée un **utilisateur qui a changé de nom**<br/>
Lorsque l’administrateur **appuie sur modifier le nom**<br/>
Et que, après modification, **il appuie sur le bouton valider**<br/>
Alors **un message de validation s’afficher en haut à droite de la page**<br/>
Et **les nouvelles données sont enregistrés dans la DB**<br/>

> <u>Scénario 3</u> : Toutes les données sont valides<br/>
Etant donné que **les données sont valides**<br/>
Lorsque **l’administrateur appuie sur valider**<br/>
Alors **un message de validation s'affiche en haut à droite de la page**<br/>
Et **les données ne sont pas enregistrés dans la DB**<br/>

> <u>Scénario 4</u> :Les données sont invalide ou vide<br/>
Etant donné que **Les données sont invalide ou vide**<br/>
Lorsque **le administrateur appuie sur envoyer**<br/>
Alors **un message d'erreur s'affiche en haut à gauche de la page**<br/>
Et **les données ne sont pas enregistrés dans la DB**<br/>

### 🖼 Maquette

[]!(https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Membre2.png)
### Responsable

Le responsable de cette tache est **Ikram**. <br/>
Personne en charge de la vérification : **Mathis**<br/>
Durée : 10 H<br/>

