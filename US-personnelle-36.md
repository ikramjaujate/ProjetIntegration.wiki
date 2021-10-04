> L'utilisateur recevra une notification chaque fois qu'une personne voudra passer la porte accompagnée du grade la cette personne pour savoir qui essaye de rentrer dans l'établissement

Type d'utilisateur:
---
 L'utilisateur qui recevra la notification est l'administrateur.

     
Scénario:
---

> Etant donné un membre de l'établissement avec un certain grade, lorsque ce membre tente de rentrer dans une pièce à laquelle il a accès, alors il est reconnu par la caméra et la porte se déverrouille.

> Etant donné un membre de l'établissement avec un certain grade, lorsque ce membre tente de rentrer dans une pièce où il n'a pas accès, alors une notification sera envoyée à l'administrateur (sms et notification sur l'application web) indiquant le nom et le grade de la personne souhaitant rentrer et l'accès est refusé au membre.

> Etant donné une personne inconnue, lorsque cette personne tente de rentrer dans une pièce où il n'a pas accès, alors une notification sera envoyée à l'administrateur (sms et notification sur l'application web) indiquant qu'une personne souhaite rentrer et l'accès est refusé. (voir US 28)

Préconditions:
---

- **Techniques:**
  
  - Il faut que le visage soit enregistré au préalable dans la base de données
  - Il faut que l'utilisateur ait un grade assigné (permissions d'entrées)

Responsable et estimation de temps:
---
La responsable de cette tâche est Julie, cette US a été vérifiée par Geoffrey Brogniet
L'estimation de temps est de **10 heures**

Critères de validation:
---
- [ ] La caméra reconnait le visage
- [ ] L'accès est vérifié selon le grade de la personne
- [ ] Une notification est envoyée à l'administrateur sur l'application web indiquant que le membre avec tel grade a tenté de rentrer 
- [ ] Un sms est envoyé à l'administrateur indiquant que le membre avec tel grade a tenté de rentrer


Maquette:
---
![Accueil](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Accueil2.png)