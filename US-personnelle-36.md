> L'utilisateur recevra une notification chaque fois qu'une personne voudra passer la porte accompagnée du grade la cette personne pour savoir qui essaye de rentrer dans l'établissement

Type d'utilisateur:
---
 L'utilisateur qui recevra la notification est l'administrateur

     
Scénario:
---

**Etant donné** un membre de l'établissement avec un certain grade, **lorsque** ce membre tente de rentrer dans une pièce où il n'a pas accès, **alors** une notification sera envoyée à l'administrateur (sms et notification sur l'application web) indiquant le nom et le grade de la personne souhaitant rentrer et l'accès est refusé au membre.

Scénario cas d'erreur:
---


Préconditions:
---

- **Techniques:**
  
  - Il faut que le visage soit enregistré au préalable dans la base de données
  - Il faut que l'utilisateur ait un grade assigné (permissions d'entrées)

Responsable:
---
La responsable de cette tâche est Julie.
La personne en charge de la validation est Julie
L'estimation de temps est de **10 heures**

Maquette:
---
https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Accueil2.png
