Analyste : Cécile   
Responsable : Cécile (US personnelle)    
Vérificateur : Merwan   
Utilisateur : Admin     
Temps estimé : 1h 
Temps réel : 1h30  

# En tant qu'utilisateur, je souhaite pouvoir télécharger des photos dans ma galerie personnelle afin de garder une trace en local.   


✏ Description 
--------------
Dans la page de la galerie, se trouve toutes les photos que l'admin à capturé pour garder une trace. Afin de pouvoir utiliser les images il peut les conserver en local sur sa machine. Pour cela, il a la possibilité d'enregistrer sa photo via un bouton. 

📍 Pré-conditions
-----------------
* La page galerie photo doit exister 
* La page galerie photo doit contenir des photos 


✔ Critère de réussite 
---------------------
En tant qu'admin, je m'attends à ce que lorsque je clique sur le bouton, la vidéo/photo se télécharge.  

**Scénario 1** : Le téléchargement se fait entièrement.   

Etant donné *qu'il y a des photos dans la galerie du site*  
Lorsque *le client clique sur le bouton*  
Alors *la photo se télécharge dans en local chez l'admnin*  

**Scénario 2** : Le téléchargement a été intérompu car le client a fermé sa session avant la fin  du telechargement. 

Etant donné *que le client à intérompu sa session*  
Lorsque *le fichier était en cours de téléchargement*   
Alors  *le telechargement à été annulé*  

💯 Validation de la US 
--------------------
En tant qu'utilisateur je m'attends à ce que lorsque je clique sur le bouton de téléchargement de la page galerie, la photo se télécharge en local sur ma machine. 

⚙ Tâches techniques lié à la US 
----------------------------------
- ajouter un bouton 
- mettre en place le téléchargement

🖼 Maquette de la page qui contient la fonctionnalité. 
------------------------------------------------------
![Maquette ](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/Maquettes/Images.png)


