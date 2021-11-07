19. En tant qu’utilisateur, je souhaite que ma caméra s’allume lorsqu’il y a un mouvement devant elle afin de reconnaître les éventuelles personnes qui souhaiteraient rentrer


## Description 
Afin d'être plus écologique nous avons décider de ne pas laisser la caméra allumer tout le temps. C'est pour ça qu'elle devra s'allumer seulement en cas de besoin. De plus, un capteur de mouvement sera utiliser pour détecter les mouvements devant la caméra .
Si la personne est reconnue, la porte s'ouvre en conséquence . Néanmoins si elle n'est pas reconnue, la porte restera fermée et un indicateur de refus d'accès sera émis



## Critères d'acceptation :

* En tant qu'utilsateur, lorsque que je me présente devant la caméra je m'attends à ce que la caméra s'allume pour qu'elle puisse effectuer la reconnaissance faciale.

* En tant qu'utilsateur, lorsque je m'éloigne de point de detecté je m'attends à ce que la caméra s'éteint jusqu'au prochain mouvement.


## Exemple générique : 

* En tant que membre du personnel de l'établissement
* Je veux que la caméra s'allume 
* Afin de me reconnaître 


Scénario 1 : Le capteur détecte un mouvement d'une personne reconnue (scénario générique)

Etant donné que le capteur détecte un mouvement 
Et que le visage est reconnu
Et que la caméra fonctionne
Lorsque la personne veut rentré 
Alors la porte s'ouvre à la personne
Et que la caméra s'éteint après passage

Scénario 2 : Le capteur détecte un mouvement d'un inconnu

Etant donné que le capteur détecte un mouvement 
Et que le visage n'est pas reconnu 
Lorsque la personne veut entrer
Alors on s'assure que la porte reste fermé 
Et que la caméra s'éteint après passage

Scénario 3 : Le capteur détecte un mouvement mais la caméra ne s'allume pas 

Etant donné que le capteur détecte un mouvement 
Et que la caméra ne s'allume pas 
Lorsque la personne veut entrer 
Alors on s'assure que la porte s'ouvre manuellement
Et que la caméra s'éteint après passage


## Responsable 

Le responsable de cette tache est Alexandre . 
Personne en charge de la validation : 
Durée : 10H

## Taches techniques 

Connecter le capteur au rasperryPi
Mettre en relation le capteur et les autres plugin du rasperry 
Faire fonctionner le capteur de mouvement
Régler la sensibilité du capteur de mouvement
Modifier la page des caméras afin de couper le flux vidéo et la caméra sans devoir raffraichir la page



Maquette

Pas de maquette disponible 