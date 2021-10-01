## US 25
En tant qu'utilisateur, je souhaite pouvoir modifier et/ou supprimer les données d’un utilisateur. 

Description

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
 
## Critère de validation 

- Carte utilisateur
- Champ “Nom, prénom”
- Champ “Photo”
- Champ “Grade”
- Bouton “Valider”


## Exemple générique
En tant qu’administrateur, 
je souhaite pouvoir modifier et/ou supprimer les données d’un utilisateur afin d’éviter que une personne ait accès à une zone interdite. 

## Scénario 1 : L’utilisateur modifie son grade
Étant donné un **utilisateur qui n’a plus le bon grade**
Lorsque l’administrateur **appuie sur modifier le grade**
Et que, après modification, **il appuie sur le bouton valider**
Alors **un message de validation s’afficher en haut à droite de la page**
Et l’utilisateur **n’a plus les permissions qu’avant**
Et **les données sont enregistrés dans la DB**


## Scénario 2 :  L’utilisateur change de nom/prénom
Étant donnée un **utilisateur qui a changé de nom**
Lorsque l’administrateur **appuie sur modifier le nom**
Et que, après modification, **il appuie sur le bouton valider**
Alors **un message de validation s’afficher en haut à droite de la page**
Et **les nouvelles données sont enregistrés dans la DB**

## Scénario 3 : Toutes les données sont valides

Etant donné que **les données sont valides**
Lorsque **l’administrateur appuie sur valider**
Alors **un message de validation s'affiche en haut à droite de la page**
Et **les données ne sont pas enregistrés dans la DB**

## Scénario 4 : Les données sont invalide ou vide

Etant donné que **Les données sont invalide ou vide**
Lorsque **le administrateur appuie sur envoyer**
Alors **un message d'erreur s'affiche à ‘la page**
Et **les données ne sont pas enregistrés dans la DB**



# Responsable

Le responsable de cette tache est Ikram. 
Personne en charge de la validation : Ikram
Durée : 10 H

