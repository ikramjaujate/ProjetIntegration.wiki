# Liste US triées par ordre de priorité

### 1. Connexion caméra au Raspberry
> En tant qu’utilisateur, <br>
je souhaite pouvoir connecter la/les caméra(s) au Raspberry <br>
>afin d'avoir accès au système de reconnaissance faciale. 

<details><summary>Détails de la user story</summary><hr>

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

### 2. Connexion Raspberry au réseau privé
> En tant qu'utilisateur, <br>
je souhaite pouvoir connecter le Raspberry au réseau privé <br> 
> afin d'avoir une connexion sécurisée.

<details><summary>Détails de la user story</summary><hr>
 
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

### 3. Reconnaissance faciale via la caméra
> En tant qu’utilisateur, <br>
je veux que la caméra me reconnaisse instantanément <br>
> afin de déverrouiller la porte.

<details><summary>Détails de la user story</summary><hr>
 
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

### 4. Création de membres
> En tant qu’utilisateur, <br>
je souhaite pouvoir ajouter/créer des utilisateurs via une caméra <br>
> afin de leur permettre de déverrouiller la porte.

<details><summary>Détails de la user story</summary><hr>
 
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

### 5. Création de grades
> En tant qu'utilisateur, <br>
je souhaite pouvoir créer des grades <br>
> afin de donner des droits à certains utilisateurs pour certaines portes.

<details><summary>Détails de la user story</summary><hr>
 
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

### 6. Interface web
> En tant qu’utilisateur, <br>
je souhaite avoir une interface web <br>
> afin de pouvoir gérer les caméras/utilisateur facilement.

<details><summary>Détails de la user story</summary><hr>
 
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
<details><summary>US plus petites</summary>

**En tant qu'utilisateur, je souhaite pouvoir trier mes caméras selon leurs status, afin
d'obtenir une vue clair.** 


En tant qu'utilisateur, je souhaite posséder une page qui reprend l'ensemble de mes caméras, 
afin de faciliter le monitoring. **=> Us numéro 16** 

En tant qu'utilisateur, je souhaite pouvoir ajouter une caméra depuis la page des caméras, 
afin d'augmenter le nombre de zone sécurisé. **=> US numéro 31**

En tant qu'utilisateur, je souhaite posséder un idicateur lumineux de l'état de ma caméra 
afin de connaitre rapidement son état. **=> US numéro 11 **

En tant qu'utilisateur, je souhaite voir l'état de mes caméras afin de rapidement savoir quels caméras sont actives. => **US numéro 22**

En tant qu'utilisateur, je souhaite pouvoir allumer et eteindre mes caméras afin de ne 
pas les laisser tourner dans le vide. => **US numéro 11/12**

En tant qu'utilisateur, je souhaite accéder au live de la caméra en cliquant dessus afin 
de surveiller les portes. => **US numéro 8/17**

En tant qu'utilisateur, je souhaite pouvoir prendre une photo du live afin de conserver 
une trace. => **US numéro 9** 

En tant qu'utilisateur, je souhaite pouvoir prendre une vidéo du live afin de conserver 
une trace. => **US numéro 29**

En tant qu'utilisateur, je souhaite pouvoir supprimer les caméras afin de ne 
pas en garder des inutiles. **=> US numéro 41**

</details>

### 7. Déverrouillage serrure selon le grade
> En tant qu’utilisateur, <br>
je souhaite que la serrure se déverrouille automatiquement si j’ai le bon grade <br>
> afin d'accéder à l'établissement.

<details><summary>Détails de la user story</summary><hr>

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

### 8. Visionnage de la caméra à distance
> En tant qu’utilisateur, <br>
je souhaite voir ma caméra à distance <br>
> afin de voir ce qu'il se passe devant la porte.

<details><summary>Détails de la user story</summary><hr>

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

### 9. Capture photo de la caméra
> En tant qu’utilisateur, <br>
je souhaite pouvoir capturer en photo ma caméra à l’état actuel <br>
> afin de garder une trace.

### 10. Réception images des personnes devant la caméra
> En tant qu’utilisateur, <br>
je souhaite recevoir des photos des personnes se trouvant devant la caméra <br>
> afin de savoir qui essaye de rentrer dans l'établissement.

<details><summary>Détails de la user story</summary><hr>
 
* ⏰ ```Durée estimée``` : 4h30
* 📃 ```Description``` :  

```
Système permettant de recevoir l'image prise lorsque l’on prend une photo la caméra en live. 
L’utilisateur reçoit une notification lui précisant que la photo a bien été prise, et qu’il peut 
la visualiser dans la page adéquate. De plus, la notification possède le lien allant vers la page 
contenant les photos prises par l'utilisateur depuis le début. Dans la notification se trouve 
également la photo tout juste prise, que l'utilisateur peut donc visualiser en grand, en cliquant dessus. 
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Placer une notification lorsque l'utilisateur prend une photo
  - Placer l'image toute juste prise dans la notification
  - Placer le lien de la page contenant les photos prises depuis le début
```

* 🔓 ```Critères d'acceptation``` :

```
  - En tant qu'utilisateur, je m’attends à ce que lorsque je prends une photo de la caméra et que
  celle-ci fonctionne, je reçoive une notification de confirmation.
  - En tant qu'utilisateur, je m’attends à ce que lorsque je reçois une notification confirmant ma
  capture photo, je puisse visionner la photo en question depuis la notification.
  - En tant qu'utilisateur, je m’attends à ce que lorsque je clique sur l'image contenue dans la
  notification de confirmation, l'image s'agrandisse et prenne tout mon écran.
  - En tant qu'utilisateur, je m’attends à ce que lorsque je reçois une notification confirmant 
  ma capture photo, la notification contienne un lien vers la page possédant toutes les photos que j'ai prise depuis le début.
  - En tant qu'utilisateur, je m’attends à ce que lorsque je prends une photo de la caméra et 
  que celle-ci échoue, je reçoive une notification d'erreur.

```

* 👥 ```Responsables``` : Analyste *Clémentine, Ikram* - Principal *Ikram, Clémentine* - Vérificateur *Corentin*
<hr></details>

### 11. Connaissance état caméra
> En tant qu’utilisateur, <br>
je souhaite connaître rapidement l’état de ma caméra à distance <br>
> afin de savoir si elle est fonctionnelle. 3h

### 12. Extinction caméra à distance
> En tant qu’utilisateur, <br>
je souhaite pouvoir éteindre ma caméra à distance <br>
> afin d'économiser de l'énergie.

<details><summary>Détails de la user story</summary><hr>

* ⏰ ```Durée estimée``` : 2h
* 📃 ```Description``` : 

```
Il doit être possible d'éteindre sa caméra à distance en appuyant sur un bouton. Cela signifie 
qu'il ne doit plus être possible de visionner la vidéo en live d'une camera depuis le site web.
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

### 13. Activation caméra à distance
> En tant qu’utilisateur, <br>
je souhaite pouvoir allumer ma caméra à distance <br>
> afin de permettre aux utilisateurs acceptés de rentrer dans l'établissement.

<details><summary>Détails de la user story</summary><hr>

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

### 14. Notification lorsque la caméra s'éteint
> En tant qu’utilisateur, <br>
je souhaite être informé lorsque ma caméra s’éteint <br>
> afin de pouvoir la réactiver. 3h

<details><summary>Détails de la user story</summary><hr>

Analyste : *Julie*
Principal : *Julie, Alexandre*
Vérificateur : *Corentin*

Durée estimée
----------------
3 heures

Description :
----------------
Lorsque la caméra s'éteint (déconnection) abruptement, l'utilisateur reçoit une notification le prévenant afin qu'il puisse la réactiver le plus rapidement possible.

Critères d'acceptation 
----------------
- En tant qu'utilisateur, je m’attends à ce que je le système remarque que la caméra est déconnectée.
- En tant qu'utilisateur, je m’attends à ce que je reçoit une notification lorsque la caméra se déconnecte.
- En tant qu'utilisateur, je m’attends à ce que lorsqu'il y a un indicateur rouge à côte de ma caméra, celle-ci soit déconnectée.

<hr></details>

### 15. Aspect physique de la caméra sécurisé
> En tant qu’utilisateur, <br>
> je souhaite que l’accès physique à la caméra soit sécurisé <br>
> afin d’empêcher tout le monde d’y avoir accès. 3h

### 16. Visualisation du nombre caméra
> En tant qu'utilisateur, <br>
je souhaite voir combien de caméra j'ai <br>
> afin de pouvoir choisir laquelle utiliser.

### 17. Choix caméra à voir en live
> En tant qu'utilisateur, <br>
je souhaite pouvoir choisir la caméra à voir en live <br>
> afin de voir ce qu'il se passe devant l'entrée. 2h

### 18. Enregistremement caméra lors de mouvement
> En tant qu’utilisateur, <br>
je voudrais que la caméra enregistre automatiquement les moments où une personne s’approche du bâtiment <br>
> afin que je puisse identifier chaque personne qui passe. 30h

### 19. Activation caméra lors de mouvement
> En tant qu’utilisateur, <br>
je souhaite que ma caméra s’allume lorsqu’il y a un mouvement devant elle <br> 
> afin de pouvoir reconnaître les éventuelles personnes qui souhaiteraient rentrer.

&ensp; ```US PERSONNELLE``` détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-19]].

### 20. Identification compte personnel
> En tant qu’utilisateur, <br>
je souhaite pouvoir m’identifier <br>
> afin d’accéder à mes données personnelles. 10h

### 21. Indicateur reconnaissance faciale
> En tant qu’utilisateur, <br>
je souhaite avoir un indicateur après ma reconnaissance faciale <br>
> afin de savoir si l’opération est un succès ou non.

<details><summary>Détails de la user story</summary><hr>

* ⏰ ```Durée estimée``` : 2h
* 📃 ```Description``` : 

```
Système permettant d'avoir un retour concernant la reconnaissance faciale, afin de savoir si 
celle-ci a échoué, ou si celle-ci a réussi et que je suis autorisé à passer.
Il existe donc 3 résultat possible.
Ce retour se fera, pour l'instant, par des LEDs de couleur, et selon le résultat de la reconnaissance 
faciale, la LED avec la couleur adéquate s'allume.
Différents résultats possibles :
  Vert = autorisé
  Rouge = refusé ou inconnu
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Connecté le Raspberry à une LED verte
  - Connecté le Raspberry à une LED rouge
  - Lier le résultat de la reconnaissance faciale aux LEDs
```

* 🔓 ```Critères d'acceptation``` :

```
  - En tant qu'utilisateur, je m’attends à ce que lorsque la caméra me reconnaisse et que je suis 
  autorisé, la LED verte s'allume.
  - En tant qu'utilisateur, je m’attends à ce que lorsque la caméra me reconnaisse et que je suis 
  refusé, la LED rouge s'allume.
```

* 👥 ```Responsables``` : Analyste *Clémentine, Corentin* - Principal *Corentin, Ikram, Clémentine*  - Vérificateur  *Julie*
<hr></details>

### 22. Indicateur état caméra
> En tant qu'utilisateur, <br>
je souhaite avoir un indicateur représentant la connexion de ma caméra <br>
> afin de m'assurer qu’elle soit prête à fonctionner.

<details><summary>Détails de la user story</summary><hr>

* ⏰ ```Durée estimée``` : 2h
* 📃 ```Description``` : 

```
Système permettant de connaitre l'état de chacune des caméras liée à l'application. Il existe 3 états possible :
  - connectée et active 
  - connectée et désactivée
  - déconnectée 
Selon l'état, une couleur apparait à côté de la caméra en question sur l'application web, pour préciser son état.
Vert = connectée et activée
Orange = connectée et désactivée
Rouge = déconnectée
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Détecter l'état de la caméra (connectée ; active ou désactive, et déconnectée)
  - Implémenter une page reprenant le statut des caméras
  - Lier à la DB
      - table caméra
  - Rafraichir les états de temps à autre sans avoir à rafraichir la page 
```

* 🔓 ```Critères d'acceptation``` :

```
  - En tant qu'utilisateur, je m’attends à ce que lorsqu'il y a un indicateur vert à côte de ma caméra, celle-ci soit connectée et active.
  - En tant qu'utilisateur, je m’attends à ce que lorsqu'il y a un indicateur orange à côte de ma caméra, celle-ci soit connectée et désactivée.
  - En tant qu'utilisateur, je m’attends à ce que lorsqu'il y a un indicateur rouge à côte de ma caméra, celle-ci soit déconnectée.
```

* 👥 ```Responsables``` : Analyste *Clémentine, Corentin* - Principal *Corentin, Ikram, Clémentine* - Vérificateur *Alexandre*
<hr></details>

### 23. Assignation actions des caméras aux grades
> En tant qu'utilisateur, <br>
je souhaite pouvoir assigner l'action des caméras pour chaque grade <br>
> afin de pouvoir gérer les permissions qu'un grade peut avoir face à chacune des caméras.

&ensp; ```US PERSONNELLE``` détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-23]].

### 24. Création membres
> En tant qu'utilisateur, <br>
je souhaite pouvoir créer des utilisateurs <br>
> afin qu'ils puissent avoir accès ou non à l'établissement.

&ensp; ```US PERSONNELLE``` détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-24]].

### 25. Assignation grade aux membres
> En tant qu'utilisateur, <br>
je souhaite pouvoir assigner un rôle à un utilisateur <br>
> afin de donner des droits à certains utilisateurs pour certaines portes. 10h

### 26. Modification données membres
> En tant qu'utilisateur, <br>
je souhaite pouvoir modifier et/ou supprimer les données d’un membre<br>
> afin de garder ses données à jour.

&ensp; ```US PERSONNELLE``` détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-25]].

### 27. Application multiplateformes 
> En tant qu’utilisateur, <br>
je souhaite pouvoir utiliser l’application sur différentes plateformes <br>
> afin de pouvoir utiliser l'application partout où je suis. 25h

### 28. Notification reconnaissance faciale refusée
> En tant qu’utilisateur, <br>
je souhaite recevoir une notification si une reconnaissance faciale ne donne pas de résultat <br>
> afin d'être alerté si quelqu'un tente de rentrer chez moi.

&ensp; ```US PERSONNELLE``` détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personelle-Corentin]].

### 29. Enregistrement manuel de vidéo
> En tant qu’utilisateur, <br>
je souhaite pouvoir enregistrer une vidéo de ce que ma caméra filme en l’état actuel <br>
> afin de garder une trace de ce qu'il se passe. 10h

### 30. Modification données personnelles
> En tant qu’utilisateur, <br>
je souhaite pouvoir gérer mes données personnelles <br>
> afin de modifier celles-ci ou non.

<details><summary>Détails de la user story</summary><hr>

* ⏰ ```Durée estimée``` : 5h
* 📃 ```Description``` : 

```
Système permettant de modifier ses données personnelles, telles que :
  - modification du mot de passe
  - activation/désactivation d'un mode de couleur sombre
  - activation/désactivation d'un mode de couleur adapté aux daltoniens
```

* 📌 ```Tâches techniques et non techniques``` : 

```
  - Implémenter la page web reprenant les différentes modifications possibles du profil utilisateur 
  - permettre la modification du mot de passe (se change dans la DB)
  - Système de notification par mail lorsque le mot de passe change
```

* 🔓 ```Critères d'acceptation``` :

```
  - En tant qu'utilisateur, je m’attends à ce que lorsque je change mon mot de passe, celui-ci soit 
  changé dans la base de données et la prochaine fois que je me connecte, mon nouveau mot de passe 
  soit demandé.
  - En tant qu'utilisateur, je m'attends à ce que lorsque je change mon mot de passe, je sois informé 
  par mail.
  - En tant qu'utilisateur, je m'attends à ce que lorsque je reçoive un mail m'informant que mon 
  mot de passe a changé, je puisse appeler de l'aide dans le cas où ce n'est pas moi qui ai modifié 
  mon mot de passe.
  - En tant qu'utilisateur, je m'attends à ce que lorsque je modifie le thème du site, les couleurs 
  du site s'adaptent.
```

* 👥 ```Responsables``` : Analyste *Clémentine* - Principal *Alexandre, Clémentine* - Vérificateur *Cécile*
<hr></details>

### 31. Ajout caméra
> En tant qu'utilisateur, <br>
je souhaite pouvoir ajouter une caméra à la zone <br>
> afin d'avoir une zone plus sécurisée. 8h

### 32. Téléchargement vidéos et photos
> En tant qu’utilisateur, <br>
je souhaite pouvoir télécharger des vidéos et des photos dans ma galerie personnelle <br>
> afin de garder une trace indéfiniment localement. 

&ensp; ```US PERSONNELLE``` détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Us-Personelle--32]].

### 33. Dossier vidéos enregistrées automatiquement
> En tant qu’utilisateur, <br>
je souhaite pouvoir retrouver l’ensemble des vidéos qui contiennent un mouvement détecté dans un endroit spécifique <br>
> afin de garder une trace sur mon compte. 6h

### 34. Dossier vidéos enregistrées manuellement
> En tant qu’utilisateur, <br>
je souhaite pouvoir retrouver l’ensemble de mes vidéos et photos enregistrées dans un endroit approprié <br>
> afin de choisir si je garde celles-ci ou non. 6h

### 35. Notification personne recherchée
> En tant qu’utilisateur, <br>
je souhaite être informé si une caméra repère une personne recherchée <br>
> afin de pouvoir réagir au potentiel danger. 10h

### 36. Notification grade
> En tant qu'utilisateur, <br>
je souhaite avoir la possibilité de recevoir une notification en fonction du grade se trouvant devant une certaine caméra <br>
> afin de savoir que cette personne n'est pas supposée être là.

&ensp; ```US PERSONNELLE``` détaillée entièrement sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/US-personnelle-36]].

### 37. Choix qualité vidéo et photo
> En tant qu’utilisateur, <br>
je souhaite pouvoir décider de la qualité des vidéos et des photos <br>
> afin de mieux gérer ma bande passante. 4h

### 38. Suppression automatique des vidéos
> En tant qu’utilisateur, <br>
je souhaite que les vidéos contenant un mouvement détecté soient supprimées automatiquement au bout de 7 jours <br>
> afin d'économiser de l'espace de stockage. 5h

### 39. Suppression manuelle des vidéos et photos
> En tant qu’utilisateur, <br>
je souhaite pouvoir supprimer les vidéos et photos enregistrées <br>
> afin d'économiser de l'espace de stockage. 3h

### 40. Multitude de caméras
> En tant qu’utilisateur, <br>
je souhaite pouvoir gérer plusieurs caméras indépendamment depuis un même compte <br>
> afin d'avoir une vision sur les différentes entrées de l'établissement. 6h

### 41. Suppression d'une caméra
> En tant qu'utilisateur, <br>
je souhaite pouvoir supprimer une caméra à la zone <br>
> afin de pouvoir retirer les caméras dont je n'ai plus besoin. 2h

### 42. Activation alarme
> En tant qu’utilisateur, <br>
je souhaite pouvoir déclencher une alarme si je vois une personne mal intentionnée <br>
> afin de la dissuader de forcer la porte. 5h

### 43. Automatisation de la porte
> En tant qu’utilisateur, <br>
je souhaite que la porte s’ouvre et se ferme automatiquement <br>
> afin d'empêcher d'autres personnes de rentrer/sortir de l'établissement. 10h

### 44. Sécurité physique des membres
> En tant qu'utilisateur, <br>
je souhaite que la porte ne se referme pas sur moi lorsque je la traverse, <br>
> afin de ne pas me blesser. 5h