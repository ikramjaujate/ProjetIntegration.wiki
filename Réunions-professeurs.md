## Sprint 1 7/10
## Coaching1 14/10


## Sprint 2 21/10/2021 : prise note : alexandre
Sprint présentation :
Remarque du prof :
-Il faut rajouter une US pour ne pas écraser la personne lorsque la porte s’ouvre automatiquement
Mais avec une porte coulissante il ne faut pas vraiment
Même si ce n’est pas à implémenter, il faut montrer qu’on a penser au fait de ne pas fermer la porte sur une personne
-US 6 : trop large il faut la séparé en plusieurs US (en tant qu’utilisateur je veux voir le statut de la caméra, en tant qu’utilisateur je veux voir la liste des caméra disponible, ..)
L’état écrit actuellement sur le site (état caméra OFF) n’est pas juste, -> état disconnect quand la caméra n’est pas disponible
RAJOUTER info supplémentaire dans le select lorsque la caméra n’atteint pas la db, quand la caméra est decconecte , off, allumée, ..
Se poser la question de l’accessibilité de l’information des caméra (bouton vert lorsque elle est ON est plus efficace qu’un mot par exemple)
-Rajouter un bouton pour activer/désactiver l’accès à toutes les caméra dans les grades Rajouter un système de tri pour les grades et/ou pouvoir changer l’ordre dans la liste des grades

Rajouter des photos pour les grades pour que ça soit plus intuitif
Schéma réseau et autre à présenter pour la semaine prochaine

## Coaching 28/10/2021 - prise note : Cécile et Julie 
noter temps réunion du planning (sprint)
ajouter cardinalités schéma db
ajouter postman partie  testing 
ajouter description schémas techniques
schéma réseau (adresses, dns, dhcp, que fait le firewall?, ...)
expliquer automatisation tests sur github dans wiki (outils, qu'est-ce qui a été mis en place)
sécurité pas dans le git (pas de mdp) - utiliser Ancible
référencement : restructurer les ressources ? Ajouter balise (selon technologie) + date de dernière consultation



Mettre le nombre d'heure que l'on a passé à faire le sprint meeting. 

Rajouter les cardinalités sur le schéma réseau (à la fin)
Mettre une forme plus précise pour les api => forme de retour 
Mettre a jour le schéma réseau => GNS3  // DNS, DHCP, des adresses.. comme dans les labos 

Si tu test l'API => ce n'est pas un test unitaire => tu passes par le réseau donc 
c'est plutôt un test d'intégration
les test unitaires testent de petits bouts de code => c'est très rapide (possibilité d'en 
lancer plusieurs à la fois )
Dans le fichier yml en local toujour test d'intégration ? Oui dès que tu vas en db 
c'est un test d'intégration. 

Attention de ne pas mettre sur le git les infos de sécurité => mettre dans le .env 
Attention à ne pas mettre les user mdp sur le git

Dans les sources :
Ajouter des balises ou trier les suivantes par catégorie 
Ajouter la date de consultation du lien au cas ou le lien meurt entre temps.

## Sprint 3 9/11 - à distance sur Teams
* mettre une poubelle pour supprimer les membres plutôt qu'une croix

## Coaching 18/11/2021 - prise note : Cécile
Architectures et schémas : port exposé NAT 22 vers 22 ?  Quand je rentre vers le 22 ou est ce que j’arrive ? Pas marqué, on doit le deviner. Server web exposé, bd exposé par défaut, créer un propre réseau pour ne pas que quand le server tombe on ai accès au reste du réseau. Besoin de faire 2 network. Tout est dans le même réseau virtuel. 
Firewall changer le port 22 -> 4000 les robots scandent les ports 22.  Comment on parle entre le raspberry et le server ? Sniffer avec Wireshark pour voir si tout passe en clair. 

Testing :  OK 
1. Unitaire frontend : ok 
2. Unitaire backend : ok
3. Integration : ok
4. EndToEnd : ok
5. Il manque une série de test. Pour être sur de ne pas être désaccord avec l’environnement déjà actif. // système, acceptation, test de compatibilité, de sécurité

Sécurité : 
HTTPS : on peut donner une utilisation pour ne pas l’utiliser pou autre chose. 
Chiffrement : 
Cryptage : Attention refaire le schéma du crypt parce que pas de salage => normalement se termine par un $ // Ici se termine par un /  changement Bcrypte=>  c’est le plus mauvais x_x 
Vérifier que les communications sont bien sécurisés. 

GDPR : 
La politique ce n’est pas ça 
Quel est l’intérêt du rgpd ? 
Mettre une liste qui reprends tout ce qui est nécessaire. 
Droit à l’oublie, temporalité…
Peut on retrouvé une personne avec les infos que l’on a ? 

Sécurité de la db : 
On peut aussi travailler avec des vus, spécifique à poster et oracle, l’utilisateur ne peut voir que ce qu’on lui propose (pour les get).
Les requêtes sont dans le code mais on peut faire des requêtes stocké dans le backend 
Bien vérifier que l’on ne peut pas modifier. 

Burpswitch => pour tester le backend 

Headers : 
Attention au cross crisping avec la bibli bootstrap
Vérifier la communication entre la caméra et le 
Réfléchir comment on va protéger les photos 

Changer le port SSSH
J'ai ça pour la réunion

## Sprint 25/11/2021 - prise note : Julie
tout doit être évalué avant la démo finale (23 décembre)
entre fin srpint 4 et démo finale = temps pour pofiner le projet 

sprint 4 :
login : avec un id généré aléatoirement comme le mot de passe (+ gestion des erreurs si mauvais mdp/ id ou champs manquant)
pas donner trop d'info lors des erreurs (ne pas dire mauvais mdp / id car plus facile pour trouver l'accès)
utiliser appli vu au labo pour tester 

CAMERA ACCUEIL !!! faute orthographe

page d'accueil = première vue du client (+ ajout de zone de tri/recherche?) changer le titre ou le retirer (mettre qq chose de plus parlant) 

paramètres :

mode dalto : vert et rouge sur page de membres (pas ok)
pour daltoninen ajout de pointiller ou tiret pour différencier les grades/utilisateurs

BDD : 

besoin de hyper protéger la bd avec les données perso 
chiffrer les communication du site vers la bd
les infos persos stockés doivent être chiffrées (meme nom, prénom) -> perte de performance ?
si tout est chiffré plus qu'une seul bd alors 
-> prof va regarder de son côté (à lui rappeler)
bien sécuriser les accès 
les image dans la db ok car à l'extérieur donc besoin de chiffrer (nommé pas par personne)

RGPD : 

stocker des données ok tant qu'on justifie k'usage MAIS si quitter entreprise, alors droit à l'oubli 
mais peut pas supp info si toujours employé

caméra tourne sur raspebry avec port 6060 mis en https : sécuriser + avec un tunnel vpn entre app et raspberry on chiffre (mettre en place un vpn)

rentrer avec qq qui a accès, si mets un truc pour bloquer la porte sécurité fini
mais donc rajouter capteur pour voir s'il y a qq chose

## Coaching 2/12/2021 - prise note : Julie
- alex : mettre sprint retrospective sur wiki (sprint 4)
- Aure : faire la srpint review (sprint 4)
- Julie : revoir les technologies wiki (Caddy NGINX)
- chiffrer répertoire dna slequel on stoqu les photos et réfkéchir à un mécanisme comment sup si personne veut enlever ses données (veracrypt)
- analyser ce qu'on peut implémenter (log des personnes qui passent)
- schéma réseau ok mais à l'avenir : montrer que zone dmz en moitié vps et en moitié docker 
- schéma réseau : firewall mettre dans zone vps
- schéma réseau : ajouter nat pour caméra + inquider port 6060
- PAS BESOIN D'IMPLEMENTER !! : pgsql, afficher une vue (ce qu'on veut comme info), non modifiables (la table est en lecture seule)

## Sprint 5 9/12 - prise de notes : Julie


- Aspect RGPD: on anonymise les photos -> droits à l'oubli -> comment rapidement retrouver les photos d'une personne prise en photo et enregistrée dans la galerie (spécifiquement les photos de cette personne) ? Les screenshots sont supprimés après 7 jours.
- Comment supprimer les photo d'un membre lorsqu'il souhaite quitter l'entreprise ? Lorsqu'un utilisateur est supprimé, ses photos le sont aussi.
- Remarque : pense à mettre des titres plus parlant pour chaque page
