Analyste : *Aurélien*
Principal : *X*

Durée estimée
----------------
5h

Description
----------------
Afin de rajouter de nouvelles personnes détectables par la caméra de surveillance, il faut pouvoir rajouter un utilisateur. Il faut donc créer une fonctionnalité sur la page "Communauté" qui permet d'ajouter un utilisateur avec son nom, ses photos et son grade.


Critères d'acceptation
----------------

- Bouton "Ajouter" (obligatoire)
- Champ "nom, prénom" (obligatoire)
- Sélection du grade (obligatoire)
- Sélection des photos du nouveau membre (optionnel)
- Bouton "Sauvegarder"


Vérification des données
----------------

- Le champ nom et prénom sont des chaînes de caractères.
- La sélection du grade est une liste déroulante qui permet de choisir le bon
- La sélection des données permet de choisir un fichier .png ou .jpeg dans les fichiers de l'ordinateur.


Exemple générique
----------------

- En tant qu'administrateur,
- Je m'attends à pouvoir ajouter un nouvel utilisateur
- Lorsque j’appuie sur le bouton "ajouter"

### Scénario 1 : tous les champ sont valides

Étant donné que toutes les valeurs sont correctes,
Lorsque l'administrateur appuie sur "sauvegarder",
Alors les données sont envoyées sur la base de données
Et un nouvel utilisateur s'affiche dans "Membres"

### Scénario  2 : Le champ "nom/prénom" contient des caractères inadéquats

Étant donné que le champ "nom/prénom" contient des caractères non valides,
Lorsque l'admin appuie sur "sauvegarder,
Le formulaire ne s'envoie pas et affiche un message en rouge spécifiant l'erreur
Et les données du formulaire sont conservées dans la page actuelle pour modification

### Scénario 3 : La sélection de grade et de photos sont vides :

Étant donné que ni la sélection du grade ni celle des photos ont été choisies,
Lorsque l'admin appuie sur "sauvegarder",
Alors le formulaire s'envoie avec le grade minimum choisi automatiquement,
Aucune photo de la personne ne s'enregistre
Et un nouvel utilisateur s'affiche dans "Membres"




Prérequis 
----------------

- US5 : création des grades
- Page communauté
- Base de données implémentées

Maquette
----------------

https://github.com/ikramjaujate/ProjetIntegration/wiki/Maquetteµ
Maquette N°1 dans la partie "Membres"