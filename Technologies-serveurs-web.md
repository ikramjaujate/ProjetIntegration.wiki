### Apache

<u>```Description```</u> : Le serveur HTTP Apache est un serveur web gratuit et open source développé par Apache Software Foundatio. Apache a connu une croissance fulgurante pour devenir l'un des serveurs web les plus populaires et les plus utilisés, alimentant plus de 37 % de tous les sites web.
Apache est écrit en langage C et est un serveur web hautement personnalisable grâce à ses tonnes de modules qui étendent les fonctionnalités du serveur web. 
Apache offre également un support d'hébergement virtuel qui vous permet d'héberger plusieurs domaines ou sites Web. En configurant des hôtes virtuels, un seul serveur peut héberger plusieurs domaines en toute simplicité et sans aucune complexité. Vous pouvez avoir exemple.com, exemple.edu, exemple.info et ainsi de suite.

<details>
<summary>Avantages et inconvénients</summary><br>

<u>```Avantages```</u> : 
1. serveur web hautement personnalisable grâce à ses tonnes de modules qui étendent les fonctionnalités du serveur web. (comme mod_file_cache pour la mise en cache, mod_ftp pour la prise en charge FTP des téléchargements de fichiers, mod_ssl pour la prise en charge des protocoles de cryptage SSL/TLS, …)
2. grâce à son riche ensemble de modules, Apache offre une prise en charge multiprotocole, notamment IPv4 et IPv6, ainsi que les protocoles HTTP, HTTP/2 et HTTPS les plus courants.
3. offre également un support d'hébergement virtuel qui vous permet d'héberger plusieurs domaines ou sites Web. En configurant des hôtes virtuels, un seul serveur peut héberger plusieurs domaines en toute simplicité et sans aucune complexité
4. peut être utilisé sur tous les systèmes d’exploitation
5. Maintenu et mis à jour activement par une communauté
6. Documentation très complète et utile
7. Les modifications apportées sont enregistrées immédiatement, même sans redémarrer le serveur.
8. Serveur Web très flexible
9. Il est régulièrement entretenu et mis à jour.
10. Facilement instalable

<u>```Inconvénients```</u> : 
1. La possibilité de modifier la configuration offre une invitation à diverses menaces lorsque vous vous mêlez du code, des portes non sécurisées s'ouvrent.
2. Problèmes de performance sur les sites Web à fort trafic
3. Reconnaître et désactiver les services et modules indésirables car les laisser en place peut entraîner de graves menaces.
4. La création d'un protocole personnalisé signifie que de nouveaux bogues seront également créés. D'où le besoin de débogueurs.

<h6>Sources : ([[1|https://www.tecmint.com/best-open-source-web-servers/]])([[2|https://serverguy.com/servers/what-is-apache-web-server/]])([[3|https://apachebooster.com/blog/about-apache-web-server-its-advantages-and-disadvantages/]])</h6>

</details>


### Nginx

<u>```Description```</u> :
Nginx est un serveur web opensource robuste et performant qui fait également office d'équilibreur de charge, de proxy inverse, de serveur proxy IMAP/POP3 et de passerelle API. Développé à l'origine par Igor Sysoev en 2004, Nginx a gagné en popularité pour dépasser ses rivaux et devenir l'un des serveurs Web les plus stables et les plus fiables.
Nginx tire sa notoriété de sa faible utilisation des ressources, de son évolutivité et de son haut niveau de concurrence. C'est le serveur Web le plus idéal pour l'hébergement de sites Web à fort trafic.
Actuellement, Nginx détient une part de marché de 31 % de tous les sites Web hébergés. 

<details>
<summary>Avantages et inconvénients</summary><br>

<u>```Avantages```</u> : 
1. Fait également office d'équilibreur de charge, de proxy inverse, de serveur proxy IMAP/POP3 et de passerelle API
2. Prend en charge plusieurs protocoles (le support SSL/TLS, l'authentification HTTP de base, l'hébergement virtuel, l'équilibrage de charge et la réécriture d'URL, …)
3. Faible utilisation des ressources (peut gérer jusqu'à 500 000 demandes par seconde avec une faible utilisation du processeur)
4. Offre une gestion de charge pour le trafic entrant car il fonctionne comme un "relais" qui offre une mise à l'échelle rapide aux serveurs http. Cela conduit à une installation rapide et facile, sans mauvaise allocation du trafic entrant et avec une prévention complète d'un meltdown.
5. Contribue à un classement efficace par Google étant donné  qu'il augmente considérablement la vitesse du site Web, ce qui est un critère de classement de Google
6. Compatibles avec plusieurs applications web (wordpress, python, dupral, phpbb, …)

<u>```Inconvénients```</u> :
1. Absence d'outils de surveillance des journaux - Écrit simplement les journaux dans des fichiers qu’il faut parcourir manuellement.
2. Possède une liste de modules moins étendue que ses concurrents
3. Limité sur le support de Windows
4. Moins de support communautaire que les autres serveurs web

<h6>Sources : ([[1|https://www.tecmint.com/best-open-source-web-servers/]])([[4|https://alterwebhost.com/nginx-web-server-guide/]])</h6>

</details>


### Caddy

<u>```Description```</u> : Écrit en Go, Caddy est un serveur web multiplateforme rapide et puissant qui peut également faire office de proxy inverse, d'équilibreur de charge et de passerelle API. Tout est intégré sans aucune dépendance.
C'est un serveur Web idéal pour exécuter des applications écrites en GO et il offre une prise en charge complète d'IPv6 et de HTTP/2 pour permettre des requêtes HTTP rapides.
Caddy a une très petite part de marché et selon W3techs, il ne représente que 0,05% de la part de marché.

<details>
<summary>Avantages et inconvénients</summary><br>

<u>```Avantages```</u> : 
1. Prend en charge le protocole HTTPS (activé par défaut) et s'occupe facilement du renouvellement des certificats SSL/TLS (se fait automatiquement).
2. prend également en charge l'hébergement virtuel, la technologie WebSockets avancée, la réécriture et la redirection d'URL, la mise en cache et le service de fichiers statiques avec compression, ainsi que le rendu markdown.
3. Supporte une variété de plateformes (Windows, Mac, Linux, Android, ARM, …)
4. L'absence de dépendances augmente sa portabilité à travers diverses distributions sans aucun conflit dans les bibliothèques.
5. Peut être contrôlé via une API

<u>```Inconvénients```</u> : 
1. Ne convient pas aux projets complexes qui nécessitent d'autres paramètres que ceux par défaut

<h6>Sources : ([[1|https://www.tecmint.com/best-open-source-web-servers/]])([[5|https://bigstep.com/blog/top-linux-web-servers-pros-and-cons]])</h6>

</details>

<h6>Toutes les sources utilisées sur cette page-ci peuvent être retrouvées sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Sources#sources-serveurs-web]].</h6>