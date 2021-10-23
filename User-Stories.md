# Liste US triées par ordre de priorité

1. En tant qu’utilisateur je souhaite pouvoir connecter la/les caméra(s) au Raspberry afin d'avoir accès au système de reconnaissance faciale. 
<details><summary>&ensp;</summary><hr>

* ⏰ ```Durée estimée``` : 2h
* 📃 ```Description``` : 

```
En tant qu'utilisateur je veux pouvoir avoir accès à mes caméra sur mon Raspberry . 
Je souhaite pouvoir avoir une interface afin de les visualisée facilement.
Celles-ci sont connectées directement en USB.
```

* 📌 ```Tâches techniques et non techniques``` :  

```
  - Récupérer un Raspberry ainsi qu'une carte micro SD
  - Installer Linux
  - Connecter les caméras via un câble USB
```

* 🔓 ```Critères d'acceptation``` : 

```
  - Linux est installé sur le Raspberry 
  - Ma/Mes caméras sont connectées en USB
  - Ma/Mes caméras sont visible sur l'interface
```

* 👥 ```Responsables``` : Analyse *Corentin, Ikram* - Principal *Corentin, Ikram* - Vérificateur *Aurélien*     
<hr></details>

2. En tant qu'utilisateur je souhaite pouvoir connecter le Raspberry au réseau privé afin d'avoir une connexion sécurisée.
<details><summary>&ensp;</summary><hr>
 
* ⏰ ```Durée estimée``` : 1h
* 📃 ```Description``` :  

```
En tant qu'utilisateur je souhaite que mon Raspberry soit sur mon réseau privé.
Afin d'avoir plus facile, je souhaite également que celui-ci puisse fonctionner sans écran ni clavier. 
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Récupérer le nom et mot de passe du wifi
  - Indiquer les bon paramètre à mon Raspberry 
```

* 🔓 ```Critères d'acceptation``` : 

```
  - Le Raspberry est visible sur mon réseau privé
  - Mon Raspberry est accessible en ssh ainsi qu'en bureau à distance
```

* 👥 ```Responsables``` : Analyse *Corentin* - Principal *Corentin* - Vérificateur *Julie*
<hr></details>

3. En tant qu’utilisateur, je veux que la caméra me reconnaisse instantanément afin de déverrouiller la porte.
<details><summary>&ensp;</summary><hr>
 
* ⏰ ```Durée estimée``` : 40h
* 📃 ```Description``` :

```
L'utilisateur pourra être reconnu instantanément grâce à la caméra située à l'entrée de l'établissement.
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Il faut que la caméra soit connectée au Raspberry et à un réseau privé
  - Il faut que le visage soit enregistré au préalable dans la base de données
```

* 🔓 ```Critères d'acceptation``` : 

```
  - Implémentation de l'interface
  - La caméra reconnait le visage 
  - Implémentation d'un carré autour du visage de l'utilisateur
  - Nom de l'utilisateur affiché ("Inconnu" si la personne n'est pas reconnue)
```

* 👥 ```Responsables``` : Analyse *Ikram, Corentin, Alexandre, Julie* - Principal *Ikram, Corentin, Alexandre, Julie* - Vérificateur *Clémentine*
<hr></details>

4. En tant qu’utilisateur, je souhaite pouvoir ajouter/créer des utilisateurs via une caméra afin de leur permettre de déverrouiller la porte.
<details><summary>&ensp;</summary><hr>
 
* ⏰ ```Durée estimée``` : 10h
* 📃 ```Description``` :  

```
À l'aide d'une page web, permet à l'administrateur du site d'ajouter des utilisateurs dans la base de données afin qu'ils puissent se faire 
reconnaître par  la reconnaissance faciale et ainsi déverrouiller certaines portes.
Pour ajouter un utilisateur, il faudra lui donner : 
  - Nom
  - Prénom
  - Grade (parmi ceux existant => US5)
  - Photo de son visage
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Implémenter une page qui permet d'ajouter un utilisateur via le site web
  - Implémenter la BDD et créer une table avec les utilisateurs
  - Lier le Raspberry Pi avec la communauté afin que la caméra reconnaisse les utilisateurs enregistrés    
```  

* 🔓 ```Critères d'acceptation``` : 

```
  - En tant qu'administrateur, je m'attends à pouvoir ajouter un nouvel utilisateur lorsque j'appuie sur le bouton "ajouter"
  - En tant qu'administrateur, je m'attends à retrouver l'utilisateur que j'ai créé lorsque je vais dans l'onglet de la communauté
  - En tant qu'utilisateur, je m'attends à être reconnu par la caméra de surveillance lorsque je suis dans une zone qui m'est autorisée
```

* 👥 ```Responsables``` : Analyse *Aurélien* - Principal *Aurélien* - Vérificateur *Alexandre*
<hr></details>

5. En tant qu'utilisateur, je souhaite pouvoir créer des grades afin de donner des droits à certains utilisateurs pour certaines portes.
<details><summary>&ensp;</summary><hr>
 
* ⏰ ```Durée estimée``` : 5h
* 📃 ```Description``` :  

```
Système qui permet de créer des grades afin de regrouper les membres ayant les mêmes permissions.
Cela permettrait de donner accès à certaines portes et en interdire d'autres selon le grade.
Cette fonctionnalité doit donc se réaliser via une page web. La page doit permettre de : 

  - Créer un grade en lui spécifiant un nom et une couleur
  - Pour chaque grade, gérer toutes les caméras existantes en précisant si l'accès est autorisé ou non 
  - Permette de placer des notifications pour une certaine caméra pour un certain grade
  - Voir rapidement le nombre de caméra autorisée et refusée par grade
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Implémenter la page web
  - Implémenter la DB
  - Mettre en place une page responsive
  - DB : créer les grades, lier une action à chaque caméra par grade
```

* 🔓 ```Critères d'acceptation``` :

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
  - En tant qu'utilisateur, je m'attends à voir le nombre de caméra autorisée et refusée par grade
 ```

* 👥 ```Responsables``` : Analyste *Clémentine* - Principal *Clémentine* - Vérificateur *Ikram*
<hr></details>

6. En tant qu’utilisateur, je souhaite avoir une interface web afin de pouvoir gérer les caméras/utilisateur facilement.
<details><summary>&ensp;</summary><hr>
 
* ⏰ ```Durée estimée``` : 10h
* 📃 ```Description``` : 

```
Lorsque l'admin se connecte sur le compte Admin, la page d'accueil doit contenir les vidéos live des caméra actives afin de pouvoir surveiller les portes. <br> 
Lors du visionnage, l'admin est libre de prendre des photos screenshot ainsi que de courtes vidéos afin de garder une trace. 
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Installer une base de donner 
  - Lier une base de donnée au frontend 
  - Récupérer l'adresse d'hébergement du Raspberry 
  - Récupérer les infos des caméra dans la base de donnée
```

* 🔓 ```Critères d'acceptation``` : 

```
  - En tant qu'Admin, je m'attends à ce que lorsque je me connecte sur mon compte, je tombe directement sur la page contenant le live des caméras. 
  - En tant qu'Admin, je m'attends à ce que lorsque je change de caméra, je change de vue live en fonction de la vue sélectionnée
  - En tant qu'Admin, je m'attends à ce que lorsque je clique sur le bouton Appareil Photo la photo soit enregistré dans la galerie de l'application. 
  - En tant qu'Admin, je m'attends à ce que lorsque je clique sur le bouton Caméra la vidéo soit enregistré dans la galerie de l'application. 
```

* 👥 ```Responsables``` : Analyste *Cécile* - Principal *Cécile* - Vérificateur *Julie*
<hr></details>

7. En tant qu’utilisateur, je souhaite que la serrure se déverrouille automatiquement si j’ai le bon grade afin d'accéder à l'établissement.

<details><summary>&ensp;</summary><hr>

* ⏰ ```Durée estimée``` : 30h
* 📃 ```Description``` : 

```
Lorsque la caméra détecte un visage autorisé, le bras du servomoteur fait un angle à 90° ce qui 
permet d'ouvrir le loquet de la porte. Après un temps (x) le loquet se referme tout seul par la 
remise à 0 du bras du servomoteur. 
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Brancher le servomoteur au Raspberry
  - Controler le bras du servomoteur grâce à un script python
  - Mettre le script python dans le scripte de la reconnaissance faciale
  - Faire bouger le bras du servomoteur lorsqu'un visage est détecté
```

* 🔓 ```Critères d'acceptation``` :

```
  - En tant qu'utilisateur, je m'attends à ce que lorsque mon visage est reconnu par la caméra, 
  le loquet se déverrouille, me permettant d'ouvrir la porte. 
  - En tant qu'admin, je m'attends à ce que lorsque le loquet s'ouvre, il se reverrouille, 10s 
  après. 
  - En tant qu'utilisateur, je m'attends à ce que lorsque la porte à été ouverte, elle reste 
  verrouillé pendant 20s.  
 ```

* 👥 ```Responsables``` : Analyste *Ikram, Corentin, Cécile* - Principal *Ikram, Corentin, Cécile* - Vérificateur *Clémentine*
<hr></details>

8. En tant qu’utilisateur, je souhaite voir ma caméra à distance afin de voir ce qu'il se passe devant la porte.

<details><summary>&ensp;</summary><hr>

* ⏰ ```Durée estimée``` : 17h
* 📃 ```Description``` : 

```
Une fenêtre contenant le flux vidéo est présent sur l'application web. Celle-ci me permet de 
visualiser en temps réel ce qu'il se passe devant la caméra.
```

* 📌 ```Tâches techniques et non techniques``` : 

```
/
```

* 🔓 ```Critères d'acceptation``` :

```
  - En tant qu'administrateur, je m'attends à ce que le flux vidéo soit transmis en direct 
  à l'application web
```

* 👥 ```Responsables``` : Analyste *Ikram, Corentin, Cécile* - Principal *Ikram, Corentin, Cécile* - Vérificateur */*
<hr></details>

9. En tant qu’utilisateur, je souhaite pouvoir capturer en photo ma caméra à l’état actuel afin de garder une trace.

<details><summary>&ensp;</summary><hr>

* ⏰ ```Durée estimée``` : 3h
* 📃 ```Description``` : 

```
/
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - /
```

* 🔓 ```Critères d'acceptation``` :

```
/ 
 ```

* 👥 ```Responsables``` : Analyste */* - Principal *Ikram, Corentin* - Vérificateur *Alexandre*
<hr></details>

10. En tant qu’utilisateur, je souhaite recevoir des photos des personnes se trouvant devant la caméra afin de savoir qui essaye de rentrer dans l'établissement. 4h30
<br>```AFAIRE```

11. En tant qu’utilisateur, je souhaite connaître rapidement l’état de ma caméra à distance afin de savoir si elle est fonctionnelle. 3h
12. En tant qu’utilisateur je souhaite pouvoir éteindre ma caméra à distance afin d'économiser de l'énergie.

<details><summary>&ensp;</summary><hr>

* ⏰ ```Durée estimée``` : 2h
* 📃 ```Description``` : 

```
Il doit être possible d'éteindre sa caméra à distance en appuyant sur un bouton. Cela signifie qu'il ne doit plus être possible de visionner la vidéo en live d'une camera depuis le site web.
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Implémentation bouton Stop
  - API pour couper le flux video
  - Cadre pour afficher image indiquant caméra off
```

* 🔓 ```Critères d'acceptation``` :

```
  - En tant qu'utilisateur, je m’attends à ce que lorsque j'appuie sur le bouton 
  Stop, mon flux vidéo s'arrête.
  - En tant qu'utilisateur, je m’attends à ce que lorsque mon flux vidéo s'arrête, 
  une image indique que la caméra est éteinte.
```

* 👥 ```Responsables``` : Analyste *Ikram, Clémentine* - Principal *Ikram, Clémentine, Corentin* - Vérificateur */*
<hr></details>

13. En tant qu’utilisateur, je souhaite pouvoir allumer ma caméra à distance afin de permettre aux utilisateurs acceptés de rentrer dans l'établissement. 2h

<details><summary>&ensp;</summary><hr>

* ⏰ ```Durée estimée``` : 2h
* 📃 ```Description``` : 

```
Il doit être possible d'allumer sa caméra à distance en appuyant sur un bouton. Cela signifie qu'il est possible de visionner la vidéo en live d'une camera depuis le site web.
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Implémentation bouton Start
  - API pour redémarrer le flux video
  - Cadre pour afficher flux video en live
```

* 🔓 ```Critères d'acceptation``` :

```
  - En tant qu'utilisateur, je m’attends à ce que lorsque j'appuie sur le 
  bouton Start, mon flux vidéo démarre.
  - En tant qu'utilisateur, je m’attends à ce que lorsque mon flux vidéo 
  démarre, l'image indiquant que ma camera est éteinte disparaisse.
```

* 👥 ```Responsables``` : Analyste *Ikram, Clémentine* - Principal *Ikram, Clémentine, Corentin* - Vérificateur */*
<hr></details>

14. En tant qu’utilisateur, je souhaite être informé lorsque ma caméra s’éteint afin de pouvoir la réactiver. 3h
<br>```AFAIRE```

15. En tant qu’utilisateur je souhaite que l’accès physique à la caméra soit sécurisé afin  d’empêcher tout le monde d’y avoir accès. 3h
16. En tant qu'utilisateur, je souhaite voir combien de caméra j'ai afin de pouvoir choisir laquelle utiliser.

<details><summary>&ensp;</summary><hr>

* ⏰ ```Durée estimée``` : 5h
* 📃 ```Description``` : 

```
/
```

* 📌 ```Tâches techniques et non techniques``` : 

```
/
```

* 🔓 ```Critères d'acceptation``` :

```
/  
 ```

* 👥 ```Responsables``` : Analyste */* - Principal *Aurélien, Cécile* - Vérificateur *Corentin*
<hr></details>

17. En tant qu'utilisateur, je souhaite pouvoir choisir la caméra à voir en live afin de voir ce qu'il se passe devant l'entrée. 2h
<br>```AFAIRE```

18. En tant qu’utilisateur, je voudrais que la caméra enregistre automatiquement les moments où une personne s’approche du bâtiment afin que je puisse identifier chaque personne qui passe. 30h
19. En tant qu’utilisateur, je souhaite que ma caméra s’allume lorsqu’il y a un mouvement devant elle afin de pouvoir reconnaître les éventuelles personnes qui souhaiteraient rentrer.
<br> &ensp; <u>US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-19]].</u>

20. En tant qu’utilisateur, je souhaite pouvoir m’identifier afin d’accéder à mes données personnelles. 10h
<br>```AFAIRE```

21. En tant qu’utilisateur, je souhaite avoir un indicateur après ma reconnaissance faciale afin de savoir si l’opération est un succès ou non. 2h
<br>```AFAIRE```

22. En tant qu'utilisateur, je souhaite avoir un indicateur représentant la connexion de ma caméra afin de m'assurer qu’elle soit prête à fonctionner. 2h
<br>```AFAIRE```

23. En tant qu'utilisateur, je souhaite pouvoir assigner l'action des caméras pour chaque grade afin de pouvoir gérer les permissions qu'un grade peut avoir face à chacune des caméras.
<br> &ensp; <u>US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-23]].</u>

24. En tant qu'utilisateur, je souhaite pouvoir créer des utilisateurs afin qu'ils puissent avoir accès ou non à l'établissement.
<br> &ensp; <u>US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-24]].</u>

25. En tant qu'utilisateur, je souhaite pouvoir assigner un rôle à un utilisateur afin de donner des droits à certains utilisateurs pour certaines portes. 10h
<br>```AFAIRE```

26. En tant qu'utilisateur, je souhaite pouvoir modifier et/ou supprimer les données d’un utilisateur. 
<br> &ensp; <u>US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-25]].</u>

27. En tant qu’utilisateur, je souhaite pouvoir utiliser l’application sur différentes plateformes afin de pouvoir utiliser l'application partout où je suis. 25h
<br>```AFAIRE```

28. En tant qu’utilisateur, je souhaite recevoir une notification si une reconnaissance faciale ne donne pas de résultat afin d'être alerté si quelqu'un tente de rentrer chez moi.
<br> &ensp; <u>US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personelle-Corentin]].</u>

29. En tant qu’utilisateur, je souhaite pouvoir enregistrer une vidéo de ce que ma caméra filme en l’état actuel afin de garder une trace de ce qu'il se passe.

<details><summary>&ensp;</summary><hr>

* ⏰ ```Durée estimée``` : 10h
* 📃 ```Description``` : 

```
/
```

* 📌 ```Tâches techniques et non techniques``` : 

```
/
```

* 🔓 ```Critères d'acceptation``` :

```
/  
 ```

* 👥 ```Responsables``` : Analyste */* - Principal *Ikram, Corentin* - Vérificateur *Clémentine*
<hr></details>

30. En tant qu’utilisateur, je souhaite pouvoir gérer mes données personnelles afin de modifier celles-ci ou non. 5h
<br>```AFAIRE```

31. En tant qu'utilisateur, je souhaite pouvoir ajouter une caméra à la zone afin d'avoir une zone plus sécurisée. 8h
32. En tant qu’utilisateur, je souhaite pouvoir télécharger des vidéos et des photos dans ma galerie personnelle afin de garder une trace indéfiniment localement. 
<br> &ensp; <u>US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Us-Personelle--32]].</u>

33. En tant qu’utilisateur, je souhaite pouvoir retrouver l’ensemble des vidéos qui contiennent un mouvement détecté dans un endroit spécifique afin de garder une trace sur mon compte. 6h
<br>```AFAIRE```

34. En tant qu’utilisateur, je souhaite pouvoir retrouver l’ensemble de mes vidéos et photos enregistrées dans un endroit approprié afin de choisir si je garde celles-ci ou non. 6h
35. En tant qu’utilisateur, je souhaite être informé si une caméra repère une personne recherchée afin de pouvoir réagir au potentiel danger. 10h
36. En tant qu'utilisateur, je souhaite avoir la possibilité de recevoir une notification en fonction du grade se trouvant devant une certaine caméra afin de savoir que cette personne n'est pas supposée être là.
<br> &ensp; <u>US personnelle détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-36]].</u>

37. En tant qu’utilisateur, je souhaite pouvoir décider de la qualité des vidéos et des photos afin de mieux gérer ma bande passante. 4h
38. En tant qu’utilisateur, je souhaite que les vidéos contenant un mouvement détecté soient supprimées automatiquement au bout de 7 jours afin d'économiser de l'espace de stockage. 5h
39. En tant qu’utilisateur, je souhaite pouvoir supprimer les vidéos et photos enregistrées afin d'économiser de l'espace de stockage. 3h
40. En tant qu’utilisateur, je souhaite pouvoir gérer plusieurs caméras indépendamment depuis un même compte afin d'avoir une vision sur les différentes entrées de l'établissement. 6h
41. En tant qu'utilisateur, je souhaite pouvoir supprimer une caméra à la zone afin de . 2h
42. En tant qu’utilisateur, je souhaite pouvoir déclencher une alarme si je vois une personne mal intentionnée afin de la dissuader de forcer la porte. 5h
43. En tant qu’utilisateur, je souhaite que la porte s’ouvre et se ferme automatiquement afin d'empêcher d'autres personnes de rentrer/sortir de l'établissement. 10h
44. En tant qu'utilisateur, je souhaite que la porte ne se referme pas sur moi lorsque je la traverse, afin de ne pas me blesser. 5h