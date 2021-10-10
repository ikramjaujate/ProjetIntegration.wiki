Vous retrouverez ci-dessous la liste des User Stories triées de deux manières différentes : 
* [[Liste US intégrale|https://github.com/ikramjaujate/ProjetIntegration/wiki/Liste-des-user-stories/_edit#liste-us-int%C3%A9grale]]
* [[Liste US par pilier|https://github.com/ikramjaujate/ProjetIntegration/wiki/Liste-des-user-stories/_edit#liste-us-par-pilier]]

# Liste US intégrale
Voici la liste des user stories intégrale :

1. En tant qu’utilisateur je souhaite pouvoir connecter la/les caméra(s) au Raspberry afin d'avoir accès au système de reconnaissance faciale. 
<details><summary>&ensp; Description</summary><br>

* ```Durée estimée``` : 2h
* ```Description``` : 
 
      En tant qu'utilisateur je veux pouvoir avoir accès à mes caméra sur mon raspberry. 

      Je souhaite pouvoir avoir une interface afin de les visualisée facilement.

      Celles-ci sont connectées directement en USB.
* ```Tâches techniques et non techniques``` :  

       Récupèrer un raspberry ainsi qu'une carte micro SD
       Installer Linux
       Connecter les caméras via un câble USB
* ```Critère d'acceptation``` : 

      Linux est installé sur le raspberry
      Ma/Mes caméras sont connectées en USB
      Ma/Mes caméras sont visible sur l'interface
* ```Responsable(s)``` :
     Corentin et Ikram
* ```Autre chose?``` : 
     
<hr></details>

2. En tant qu'utilisateur je souhaite pouvoir connecter le Raspberry au réseau privé afin d'avoir une connexion sécurisée.
<details><summary>&ensp; Description</summary><br>
 
* ```Durée estimée``` : 1h
* ```Description``` :  

      En tant qu'utilisateur je souhaite que mon raspberry soit sur mon réseau privé.

      Afin davoir plus facile, je souhaite également que celui-ci puisse fonctionner sans écran ni clavier. 
* ```Tâches techniques et non techniques``` : 

      Récupèrer le nom et mot de passe du wifi
      Indiquer les bon paramètre à mon raspberry
* ```Critère d'acceptation``` : 

      Le raspberry est visible sur mon réseau privé
      Mon raspberry est accèssible en ssh ainsi qu'en bureau à distance
* ```Responsable(s)``` :

      Corentin
* ```Autre chose?``` :
<hr></details>

3. En tant qu’utilisateur, je veux que la caméra me reconnaisse instantanément afin de déverrouiller la porte.
<details><summary>&ensp; Description</summary><br>
 
* ```Durée estimée``` : 40h
> L'utilisateur pourra être reconnu instantanément grâce à la caméra située à l'entrée de l'établissement.


 📌 Préconditions :

- **Techniques:**
  
  - Il faut que la caméra soit connectée au Raspberry et à un réseau privé
  - Il faut que le visage soit enregistré au préalable dans la base de données

 🔍 Critère de validation :

- Implémentation de l'interface
- La caméra reconnait le visage 
- Implémentation d'un carré autour du visage de l'utilisateur
- Nom de l'utilisateur affiché ("Inconnu" si la personne n'est pas reconnue)
<hr></details>

4. En tant qu’utilisateur, je souhaite pouvoir ajouter/créer des utilisateurs via une caméra afin de leur permettre de déverrouiller la porte.
<details><summary>&ensp; Description</summary><br>
 
* ```Durée estimée``` : 10h
* ```Description``` :  

      À l'aide d'une page web, permet à l'administrateur du site d'ajouter des utilisateurs dans la base de données afin qu'ils puissent se faire 
      reconnaître par  la reconnaissance faciale et ainsi déverrouiller certaines portes.
      Pour ajouter un utilisateur, il faudra lui donner :

      - Nom
      - Prénom
      - Grade (parmis ceux existant => US5)
      - Photo de son visage

* ```Tâches techniques et non techniques``` : 

      - Implémenter une page qui permet d'ajouter un utilisateur via le site web
      - Implémenter la BDD et créer une table avec les utilisateurs
      - Lier le Raspberry Pi avec la communauté afin que la caméra reconnaisse les utilisateurs enregistrés      

* ```Critère d'acceptation``` : 

      - En tant qu'administrateur, je m'attends à pouvoir ajouter un nouvel utilisateur lorsque j'appuye sur le bouton "ajouter"
      - En tant qu'administrateur, je m'attends à retrouver l'utilisateur que j'ai créé lorsque je vais dans l'onglet de la communauté
      - En tant qu'utilisateur, je m'attends à être reconnu par la caméra de surveillance lorsque je suis dans une zone qui m'est autorisée

* ```Responsable(s)``` :
      Aurélien
* ```Autre chose?``` :
<hr></details>

5. En tant qu'utilisateur, je souhaite pouvoir créer des grades afin de donner des droits à certains utilisateurs pour certaines portes.
<details><summary>&ensp; Description</summary><br>
 
* ```Durée estimée``` : 5h
* ```Description``` :  

```
Système qui permet de créer des grades afin de regrouper les membres ayant les mêmes permissions.
Cela permettrait de donner accès à certaines portes et en interdire d'autres selon le grade.
Cette fonctionnalité doit donc se réaliser via une page web. La page doit permettre de : 

  -créer un grade en lui spécifiant un nom et une couleur
  -pour chaque grade, gérer toutes les caméras existantes en précisant si l'accès est autorisé ou non 
  -permette de placer des notifications pour une certaine caméra pour un certain grade
  -voir rapidement le nombre de caméra autorisée et refusée par grade
```

* ```Tâches techniques et non techniques``` : 

```
  - implémenter la page web
  - implémenter la DB
  - mettre en place une page responsive
  - DB : créer les grades, lier une action à chaque caméra par grade
  - (système de notification via l'application) --> pas encore ici ?
```

* ```Critère d'acceptation``` :

```
  - En tant qu'utilisateur, je m’attends à ce que lorsque j'ajoute un grade, le grade s'ajoute à la liste de grades 
  déjà existant.
  - En tant qu'utilisateur, je m’attends à ce que lorsque je crée un grade, je puisse choisir son nom et sa couleur.
  - En tant qu'utilisateur, je m’attends à ce que lorsque je crée un grade, la liste des caméras et leur 
  autorisation soient toutes interdites par défaut.
  - En tant qu'utilisateur, je m’attends à ce que lorsque je clique sur un grade, la liste des caméras et leur 
  autorisation apparaissent.
  - En tant qu'utilisateur, je m’attends à ce que lorsque je regarde un grade, le nombre de personne ayant ce grade 
  apparaisse.
  - En tant qu'utilisateur, je m'attends à pouvoir placer une notification sur certaines caméras pour certains 
  grades
  - En tant qu'utilisateur, je m'attends à voir le nombre de caméra autorisée et refusée par grade
 ```

* ```Responsable(s)``` : Analyste *Clémentine* - Principal *X*
* ```Autre chose?``` :
<hr></details>

6. En tant qu’utilisateur, je souhaite avoir une interface web afin de pouvoir gérer les caméras/utilisateur facilement.
<details><summary>&ensp; Description</summary><br>
 
* ```Durée estimée``` : 10h
* ```Description``` : 
```
Lorsque l'admin se connecte sur le compte Admin, la page d'acceuil doit contenir les vidéos live des caméra actives afin de pouvoir surveiller les portes. <br> Lors du visionnage, l'admin est libre de prendre des photo screenshot ainsi que de courtes videos afin de garder une trace. 
```
* ```Tâches techniques et non techniques``` : 
```
Installer une base de donner 
Lier une base de donnée au frontend 
Récupérer l'adresse d'hébergement du raspberry 
Récupérer les infos des caméra dans la base de donnée
```
* ```Critère d'acceptation``` : 
```
En tant qu'Admin, je m'attends à ce que lorsque je me connecte sur mon compte, je tombe directement sur la page contenant le live des caméras. 
En tant qu'Admin, je m'attends à ce que lorsque je change de caméra, je change de vue live en fonction de la vue sélectioné
En tant qu'Admin, je m'attends à ce que lorsque je clique sur le bouton Appareil Photo la photo soit enregistré dans la galerie de l'application. 
En tant qu'Admin, je m'attends à ce que lorsque je clique sur le bouton Caméra la vidéo soit enregistré dans la galerie de l'application. 
```

* ```Responsable(s)``` : Cécile Bonnet *(Redactrice)*
* ```Autre chose?``` :
<hr></details>

7. En tant qu’utilisateur, je souhaite que la serrure se déverrouille automatiquement si j’ai le bon grade afin d'accéder à l'établissement. 30h
8. En tant qu’utilisateur, je souhaite voir ma caméra à distance afin de voir ce qu'il se passe devant la porte. 17h
9. En tant qu’utilisateur, je souhaite pouvoir capturer en photo ma caméra à l’état actuel afin de garder une trace. 3h
10. En tant qu’utilisateur, je souhaite recevoir des photos des personnes se trouvant devant la caméra afin de savoir qui essaye de rentrer dans l'établissement. 4h30
11. En tant qu’utilisateur, je souhaite connaître rapidement l’état de ma caméra à distance afin de savoir si elle est fonctionnelle. 3h
12. En tant qu’utilisateur je souhaite pouvoir éteindre ma caméra à distance afin d'économiser de l'énergie. 2h
13. En tant qu’utilisateur, je souhaite pouvoir allumer ma caméra à distance afin de permettre aux utilisateurs acceptés de rentrer dans l'établissement. 2h
14. En tant qu’utilisateur, je souhaite être informé lorsque ma caméra s’éteint afin de pouvoir la réactiver. 3h
15. En tant qu’utilisateur je souhaite que l’accès physique à la caméra soit sécurisé afin  d’empêcher tout le monde d’y avoir accès. 3h
16. En tant qu'utilisateur, je souhaite voir combien de caméra j'ai afin de pouvoir choisir laquelle utiliser. 5h
17. En tant qu'utilisateur, je souhaite pouvoir choisir la caméra à voir en live afin de voir ce qu'il se passe devant l'entrée. 2h
18. En tant qu’utilisateur, je voudrais que la caméra enregistre automatiquement les moments où une personne s’approche du bâtiment afin que je puisse identifier chaque personne qui passe. 30h
19. En tant qu’utilisateur, je souhaite que ma caméra s’allume lorsqu’il y a un mouvement devant elle afin de pouvoir reconnaître les éventuelles personnes qui souhaiteraient rentrer.
> US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-19]]

20. En tant qu’utilisateur, je souhaite pouvoir m’identifier afin d’accéder à mes données personnelles. 10h
21. En tant qu’utilisateur, je souhaite avoir un indicateur après ma reconnaissance faciale afin de savoir si l’opération est un succès ou non. 2h
22. En tant qu'utilisateur, je souhaite avoir un indicateur représentant la connexion de ma caméra afin de m'assurer qu’elle soit prête à fonctionner. 2h
23. En tant qu'utilisateur, je souhaite pouvoir assigner l'action des caméras pour chaque grade afin .
> US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-23]]

24. En tant qu'utilisateur, je souhaite pouvoir créer des utilisateurs afin qu'ils puissent avoir accès ou non à l'établissement. 5h
25. En tant qu'utilisateur, je souhaite pouvoir assigner un rôle à un utilisateur afin de donner des droits à certains utilisateurs pour certaines portes.
> US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-25]]

26. En tant qu'utilisateur, je souhaite pouvoir modifier et/ou supprimer les données d’un utilisateur.  10h
27. En tant qu’utilisateur, je souhaite pouvoir utiliser l’application sur différentes plateformes afin de pouvoir utiliser l'application partout où je suis. 25h
28. En tant qu’utilisateur, je souhaite recevoir une notification si une reconnaissance faciale ne donne pas de résultat afin d'être alerté si quelqu'un tente de rentrer chez moi.
> US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personelle-Corentin]]

29. En tant qu’utilisateur, je souhaite pouvoir enregistrer une vidéo de ce que ma caméra filme en l’état actuel afin de garder une trace de ce qu'il se passe. 10h
30. En tant qu’utilisateur, je souhaite pouvoir gérer mes données personnelles afin de modifier celles-ci ou non. 5h
31. En tant qu'utilisateur, je souhaite pouvoir ajouter une caméra à la zone afin d'avoir une zone plus sécurisée. 8h
32. En tant qu’utilisateur, je souhaite pouvoir télécharger des vidéos et des photos dans ma galerie personnelle afin de garder une trace indéfiniment localement. 
> US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Us-Personelle--32]]

33. En tant qu’utilisateur, je souhaite pouvoir retrouver l’ensemble des vidéos qui contiennent un mouvement détecté dans un endroit spécifique afin de garder une trace sur mon compte. 6h
34. En tant qu’utilisateur, je souhaite pouvoir retrouver l’ensemble de mes vidéos et photos enregistrées dans un endroit approprié afin de choisir si je garde celles-ci ou non. 6h
35. En tant qu’utilisateur, je souhaite être informé si une caméra repère une personne recherchée afin de pouvoir réagir au potentiel danger. 10h
36. En tant qu'utilisateur, je souhaite avoir la possibilité de recevoir une notification en fonction du grade se trouvant devant une certaine caméra afin de savoir que cette personne n'est pas supposée être là.
> US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-36]]

37. En tant qu’utilisateur, je souhaite pouvoir décider de la qualité des vidéos et des photos afin de mieux gérer ma bande passante. 4h
38. En tant qu’utilisateur, je souhaite que les vidéos contenant un mouvement détecté soient supprimées automatiquement au bout de 7 jours afin d'économiser de l'espace de stockage. 5h
39. En tant qu’utilisateur, je souhaite pouvoir supprimer les vidéos et photos enregistrées afin d'économiser de l'espace de stockage. 3h
40. En tant qu’utilisateur, je souhaite pouvoir gérer plusieurs caméras indépendamment depuis un même compte afin d'avoir une vision sur les différentes entrées de l'établissement. 6h
41. En tant qu'utilisateur, je souhaite pouvoir supprimer une caméra à la zone afin de . 2h
42. En tant qu’utilisateur, je souhaite pouvoir déclencher une alarme si je vois une personne mal intentionnée afin de la dissuader de forcer la porte. 5h
43. En tant qu’utilisateur, je souhaite que la porte s’ouvre et se ferme automatiquement afin d'empêcher d'autres personnes de rentrer/sortir de l'établissement. 10h


# Liste US par pilier
Voici une liste des user stories du projet, elles sont repartie en 3 pilier principaux du projet : 

## Dev

### Frontend


1. En tant qu’utilisateur, je souhaite voir ma caméra à distance afin de voir ce qu'il se passe devant la porte.
1. En tant qu’utilisateur, je souhaite pouvoir capturer en photo ma caméra à l’état actuel afin de garder une trace.
1. En tant qu’utilisateur, je souhaite recevoir des photos des personnes se trouvant devant la caméra afin de savoir qui essaye de rentrer dans l'établissement.
1. En tant qu’utilisateur, je souhaite connaître rapidement l’état de ma caméra à distance afin de savoir si elle est fonctionnelle.
1. En tant qu’utilisateur je souhaite pouvoir éteindre ma caméra à distance afin d'éviter les.
1. En tant qu’utilisateur, je souhaite pouvoir allumer ma caméra à distance.
1. En tant qu’utilisateur, je souhaite être informé lorsque ma caméra s’éteint afin de pouvoir la réactiver.
1. En tant qu'utilisateur, je souhaite voir combien de caméra j'ai afin de pouvoir choisir laquelle utiliser.
1. En tant qu'utilisateur, je souhaite pouvoir choisir la caméra à voir en live afin de voir ce qu'il se passe.
1. En tant qu'utilisateur, je souhaite pouvoir créer des utilisateurs afin de choisir qui peut rentrer dans l'établissement ou non.
1. En tant qu'utilisateur, je souhaite pouvoir créer des grades afin de donner des droits à certains utilisateurs pour certaines portes.
1. En tant qu'utilisateur, je souhaite pouvoir assigner l'action des caméras pour chaque grade afin.
1. En tant qu'utilisateur, je souhaite pouvoir assigner un rôle à un utilisateur afin de donner des droits à certains utilisateurs pour certaines portes. 
1. En tant qu’utilisateur, je souhaite pouvoir utiliser l’application sur différentes plate-forme afin de pouvoir utiliser l'application partout ou je vais.
1. En tant qu’utilisateur, je souhaite recevoir une notification si quelqu’un tente de débloquer la serrure afin d'être alerté si quelqu'un tente de rentrer chez moi.
1. En tant qu’utilisateur, je souhaite pouvoir enregistrer une vidéo de ce que ma caméra filme en l’état actuel afin de garder une trace de ce qu'il se passe.
1. En tant qu’utilisateur, je souhaite pouvoir m’identifier afin d’accéder à mes données personnelles.
1. En tant qu’utilisateur, je souhaite pouvoir gérer mes données personnelles afin de modifier celles-ci ou non.
1. En tant qu'utilisateur, je souhaite pouvoir ajouter une caméra à la zone afin d'avoir une zone plus sécurisée.
1. En tant qu’utilisateur, je souhaite pouvoir télécharger des vidéos et des photos dans ma galerie personnelle afin de garder une trace indéfiniment localement.
1. En tant qu’utilisateur, je souhaite pouvoir retrouver l’ensemble des vidéos qui contiennent un mouvement détecté dans un endroit spécifique afin de garder une trace indéfiniment sur mon compte.
1. En tant qu’utilisateur, je souhaite pouvoir retrouver l’ensemble de mes vidéos et photos enregistrées dans un endroit approprié afin de choisir si je garde celles-ci ou non.
1. En tant qu’administrateur, je souhaite être informé si une caméra repère une personne recherchée afin de pouvoir réagir au potentiel danger.
1. En tant qu'utilisateur, je souhaite avoir la possibilité de recevoir une notification en fonction du grade se trouvant devant une certaine caméra afin de savoir que cette personne n'est pas censée être là
1. En tant qu’utilisateur, je souhaite pouvoir décider de la qualité des vidéos et des photos afin de .
1. En tant qu’utilisateur, je souhaite que les vidéos contenant un mouvement détecté soient supprimées automatiquement au bout de 7 jours.
1. En tant qu’utilisateur, je souhaite pouvoir supprimer les vidéos et photos enregistrées.
1. En tant qu’utilisateur, je souhaite pouvoir gérer plusieurs caméras indépendamment depuis un même compte.
1. En tant qu'utilisateur, je souhaite pouvoir supprimer des grades 
1. En tant qu'utilisateur, je souhaite pouvoir supprimer des utilisateurs 
1. En tant qu'utilisateur, je souhaite pouvoir supprimer une caméra à la zone 



***


### Backend


1. En tant qu’utilisateur, je veux que la caméra me reconnaisse instantanément.
1. En tant qu’administrateur, je souhaite pouvoir ajouter des utilisateurs à la base de données via une caméra.
1. En tant qu'administrateur, je voudrais que la caméra enregistre automatiquement les moments où une personne s’approche de la maison afin que je puisse identifier chaque personne qui sont passées.
1. En tant qu'administrateur, je souhaite pouvoir modifier les autorisations.
1. En tant qu’administrateur, je voudrais pouvoir régler la qualité de la vidéo surveillance.
1. En tant qu’utilisateur, je souhaite que ma caméra reconnaisse les personnes recherché par l’INTERPOL


***


## Electricité


1.  En tant qu'utilisateur je souhaite pouvoir connecter le Raspberry au réseau privé.
1.  En tant qu’utilisateur je souhaite pouvoir connecter la/les caméra.s au Raspberry.
1.  En tant qu’utilisateur, je souhaite que la serrure se déverrouille automatiquement si j’ai le bon grade.
1.  En tant qu’utilisateur, je souhaite que ma caméra s’allume lorsqu’il y a un mouvement devant elle.
1.  En tant qu’utilisateur, je souhaite avoir un système de secours s' il y a un souci avec le produit afin de pouvoir rentrer chez moi.
1.  En tant qu'utilisateur je souhaite avoir un indicateur représentant la connexion de ma caméra afin de m'assurer qu’elle est prête à fonctionner.
1.  En tant qu’utilisateur, je souhaite que la porte se bloque automatiquement si la personne est recherchée, afin de sécuriser ma maison.
1.  En tant qu’utilisateur, je souhaite que l’alarme se déclenche si quelqu’un tente de forcer la serrure.
1.  En tant qu’utilisateur je souhaite pouvoir allumer la caméra manuellement.
1.  En tant qu’utilisateur je souhaite pouvoir éteindre la caméra manuellement.
1.  En tant qu'utilisateur je souhaite que le Raspberry se reconnecte automatiquement au réseau privé.
1.  En tant qu’utilisateur, je souhaite que la caméra enregistre quand il y a du mouvement.
1. En tant qu'utilisateur, je souhaite avoir un retour visuel afin de savoir si je suis accepté dans l'établissement.
1. En tant qu’utilisateur, je souhaite que la porte s’ouvre automatiquement.
1. En tant qu’utilisateur, je souhaite que la caméra s’adapte à la position où je me trouve.
