# Connecter le Raspberry au WIFI :

Afin de connecter le Raspberry au WIFI, il faut d'abord connecté celui-ci en câble Ethernet.

Utilisez ensuite [cet outil](https://www.advanced-ip-scanner.com) afin de trouver l'ip du raspberry.

Une fois l'ip trouvée, renseignez la dans l'application "Connexion bureau à distance" présente sur windows. 

Renseignez ensuite l'utilisateur et le mot de passe pour vous connecter.

#  Lancer l'application : 

Ouvrez un terminal et rendez vous dans le répertoire "ProjetIntegration". 

Exécutez la commande : 'source .venv/bin/activate' afin de lancer l'environnement virtuel

Ensuite, rendez vous dans le dossier 'Reconnaissance' et exécutez la commande 'python3 app.py'.

Cette opération va lancer le script python.

# Erreurs fréquentes :

## Les modules ne sont pas détectés : 

Dans le cas ou les modules ne sont pas détectés, utilisez cette commande : 'pip3 Install -r requierements.txt'
Si Rpi.gpio n'es pas détectés, utilisez ces commandes : 

       sudo apt-get purge python{,3}-rpi.gpio
       sudo -H pip3 install --upgrade pip
       python3 -m pip install RPi.GPIO