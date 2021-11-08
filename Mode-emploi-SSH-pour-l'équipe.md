# Créer sa clé SSH

Afin de créer sa clé SSH, il faut effectuer la commande 'ssh -keygen". <br/>
Il est ensuite demandé rentrer une passphrase. Celle ci va être utilisée pour se connecter au raspberry.

# Introduire la clé SSH dans le raspberry 

Pour ce faire, il faut aller dans le dossier .ssh sur le raspberry et faire la commande 'nano authorized_keys" <br/>
Introduisez ensuite votre clé ssh dans l'éditeur de texte.

# Relancer le service ssh

Utiliser cette commande pour redémarrer le service ssh 'sudo systemctl reload sshd'

# Connexion SSH

Sur putty, renseignez l'adresse du raspberry pi (projetintegr.ddns.net). <br/>
Ensuite allez sur l'onglet "connexion/ssh/auth" et sélectionnez votre clé ssh (privée). Cliquez ensuite sur open