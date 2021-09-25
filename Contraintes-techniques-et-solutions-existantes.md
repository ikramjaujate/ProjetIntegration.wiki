




## Contraintes éventuelles

Dans un projet il existe toujours des contraintes, elles doivent être surmonté pour mené à bien la réalisation du projet. 

Voici une liste des différentes contraintes : 

### Frontend
> 
* Lien rapide entre l’application, le site web , le système de reconnaissance et la db (le client ne doit pas attendre 3H devant sa porte)
* Les différentes lois sur la reconnaissance faciale en fonction des pays de résidence


### Backend 
> 
* La qualité des images prise par la caméra (qualité du matériel utilisé /// solution : rendre la reconnaissance efficace sur la plus petite résolution : 16x16)
* Le stockage des vidéo/image de haute qualité (haute résolution = gros poids /// solution : image thermique ? )
* Rapidité de la reconnaissance (rapidité diminuée si on veut scanner chaque frame d’une vidéo)
* Les différentes poses de l’individu devant la caméra (précision et efficacité est modifié en fonction de la pose /// solution : base de données très complète ?)
* Usurpation de photo pour vaincre la sécurité (à l’aide d’un masque ou d’une photo /// solution : 3D scanning ou cligner les yeux pour valider la reconnaissance)
* Les variation de lumière (matin, soir, nuit, ..) 
* L’occlusion : lorsque l’individu à d’autres paramètre comme une barbe, une moustache, des accessoires, .. (La reconnaissance doit être toujours efficace même si le client change certains paramètre sur son visage)
* Les micros et macro expressions du visage 
* Les aspects du visage qui vieillissent avec le temps

 
## Solutions existantes sur le marché et différences

La reconnaissance faciale est actuellement un milieu en pleine expansion, les ordinateurs sont de plus en plus puissant et la reconnaissance faciale de plus en plus précise et efficace. 
Par exemple pour déverrouiller les téléphone, reconnaître les intrus lors de braquage,.. 
Les solutions existante sur le marché sont le plus souvent des sonnettes de portes connecté muni de la reconnaissance faciale, elles ne permettent que de désactivé l'alarme de la maison et non de l'ouvrir.
Il existe aussi des entreprise spécialisés créant des solutions personnalisées et en tout genre pour des particulier.
Et enfin des entreprise ayant la même fonctionnalité de base que notre produit.

### Les sonnettes connecté 

Affichage de la vidéo sur une application, déverouillage de l'alarme et reconnaissance de la famille via l'application google

* par google(nest aware) : 
 > https://www.tomsguide.com/us/nest-hello,review-5433.html   (the best, outdoor) 

 > https://www.tomsguide.com/us/nest-cam-iq,review-4593.html (indoor) 

 > https://support.google.com/googlenest/answer/9268625?hl=en 
* Autre marque : 
> https://www.cnet.com/reviews/tend-secure-lynx-indoor-camera-review/ 

Ici la fonctionnalité de base est le déverrouillage de l'alarme si la personne est reconnu ou encore simplement pour une question de sécurité à la maison. C'est un accessoire de plus à rajoute à la collection de vos appareil connecté 
Donc**la grande différence** de notre produit par rapport aux sonnettes connecté c'est qu'il permet l'ouverture d'une porte si vous êtes reconnu.

### Solution personnalisé  

```
> https://www.pathpartnertech.com/product/facial-recognition-technology/ 
Application en surcouche à des caméra déjà existantes 
Pour des utilisations diverses et variés
N'ouvre pas les portes mais peut servir de sécurité en plus en cas d'intrusion non autorisé
Peut-être utilisé dans les hopitaux, la rue, .. 
```

***

```
> https://www.vivotek.com/solutions/facial-recognition 
Application en surcouche à des caméra déjà existantes 
Pour des utilisations diverses et variés
N'ouvre pas les portes mais peut servir de sécurité en plus en cas d'intrusion non autorisé
Solution proposé pour les usine, campus, hopital, budling, bureaux,.. 
```
***
```
> https://www.tryopendoor.com/ 
Système de caméra qui se rajoute sur la porte et qui ouvre la porte si vous êtes reconnu 
prix : 250$ 
Application centralisée
Possibilité de rajouter des personnes dans la bdd via l'app 
```

***

```
> https://www.swiftlane.com/blog/face-recognition-door-access-control/ 
Prix : 1500$ à 10000$ par porte 
Sonnette avec caméra et écran intégré
Application qui centralise les données 
Possibilité de rajouter des personnes dans la bdd via l'app 
```
Mais nous proposons quelque chose de différent, une reconnaissance faciale qui permet de faire l'une des choses les plus simple : l'ouverture d'une porte. 
Et c'est la que nous sommes différent car pour sécurisé une porte le plus commun est de donné la clé à la personne qui en a besoin. Mais dans notre cas VOUS êtes la clé pour ouvrir ou non cette porte. Il vous suffira d'ajouter votre amis à la base de donnée de l'application et la porte ou les portes s'ouvriront à lui ! 
