# Frontend


### React (1)(7)(8)(11)(12)(13)

<u>```Langage```</u> : JSX

<u>```Description```</u> : React est une bibliothèque JavaScript open-source, basée sur des composants, utilisée pour créer des interfaces ou des composants d'interface utilisateur rapides et interactifs pour les utilisateurs d'applications web et mobiles. React est la bibliothèque JavaScript la plus utilisée, aux côtés de jQuery, Vue et Angular. <br><br>
Il s'agit d'une bibliothèque déclarative et très précise qui fournit un code réutilisable, ce qui améliore l'efficacité et la flexibilité des applications monopages. <br>
Ses principales caractéristiques sont SX et Virtual DOM, qui la distinguent des autres bibliothèques JavaScript. <br>
React est connu pour son efficacité dans le développement d'applications web, bien qu’il ne se limite pas à cela. 

<u>```Avantages```</u> :
1. Le DOM virtuel améliore et l'expérience de l'utilisateur et le travail du développeur (aide à mettre à jour les changements de l'utilisateur sans l'interférence des autres parties en appliquant des composants isolés)
2. React optimise la vitesse de chargement des pages ainsi que l'efficacité des applications monopages
3. Les composants React disposent d'une large gamme de logiques et de contrôles qui peuvent être réutilisés, ce qui permet de développer les applications à un rythme rapide.
4. Possède un frameworkn, React Native, qui aide à développer des applications mobiles
5. Stabilité du code assurée par un flux de données unidirectionnel (=les données parentales ne peuvent pas être affectées par des changements dans les éléments enfants)  cela permet du coup un débogage plus rapide
6. Facilite la génération simple et rapide d'applications web dynamiques car nécessite moins de codage 
7. Langage facile à intégrer
 
<u>```Inconvénients```</u> : 
1. Nécessite une compréhension de base de HTML, JavaScript, CSS
2. Manque de documentation appropriée en raison du rythme de développement élevé
3. Demande du temps pour l’apprendre jusqu’au bout
4. Le rythme de développement élevé demande de réapprendre régulièrement les nouvelles façons de faire les choses



### Vue.js (1)(14)(15)(16)

<u>```Langage```</u> : JavaScript

<u>```Description```</u> : Vue.js est un framework progressif pour la construction d'interfaces utilisateur. Ce dernier est conçu dès le départ pour pouvoir être adopté de manière incrémentielle. La bibliothèque de base se concentre uniquement sur la couche de vue et est facile à prendre en main et à intégrer à d'autres bibliothèques ou à des projets existants. <br>
Vue.js travaille principalement avec la couche de présentation. <br>
Vue.js applique des modèles basés sur HTML et JavaScript. Il peut être appliqué aussi bien à des composants représentés qu'à des applications complètes à page unique.<br>
Et pour finir, il traite les liaisons de données réactives bidirectionnelles et ne nécessite aucune bibliothèque supplémentaire.

<u>```Avantages```</u> : 
1. Utilise un DOM virtuel (ce qui ne nécessite pas de ressources importantes et toutes les modifications nécessaires sont effectuées et introduites beaucoup plus rapidement)
2. Intégration simple et réutilisation du code - Grâce à sa structure logique, possible de créer des composants flexibles et de les réutiliser
3. Clarté et simplicité - possède une plus petite surface d'API. Facile à apprendre et à utiliser en peu de temps
4. Documentation détaillée et exhaustive – Documentation à jour et bien rédigée
5. Vue.js est très petit en terme de taille et donc cela accélère le temps de performance général
6. Extensions devtools de navigateur - Ne nécessite pas de bibliothèques supplémentaires, mais possède des extensions devtools de navigateur, donc possible de modifier manuellement des composants distincts

<u>```Inconvénients```</u> : 
1. Trop grande flexibilité donc irrégularités dans le code (trop d'options offertes à l’équipe de développement peuvent amener à des approches de programmation philosophiquement différentes au sein d'une même équipe)
2. Dû au fait que Vue.js travaille avec une liaison de données bidirectionnelle, cela pose un problème concernant la façon dont le système de réactivité fonctionne
3. Manque de support pour les projets à grande échelle (Vue.js est un framework encore jeune)
4. Pas autant de plugins supportés par Vue.js comparé à d’autres frameworks


### Angular (1)(17)(18)(19)

<u>```Langage```</u> : TypeScript (compilé en JavaScript)

<u>```Description```</u> : 
Angular est un framework JavaScript open-source. Google en assure la maintenance, et son objectif principal est de développer des applications monopages. En tant que framework, Angular fournit une structure standard avec laquelle les développeurs peuvent travailler. Il permet aux utilisateurs de créer de grandes applications d'une manière facile à maintenir.
De plus, Angular travaille avec une liaison de données bidirectionnelle.
Angular s’appuie sur des modules pour que chaque membre de l'équipe puisse travailler sur sa partie du code sans avoir peur de casser quoi que ce soit dans le code d'un autre. Cela permet donc de réduire la charge pour le chevauchement des travaux et l'assurance qualité.

<u>```Avantages```</u> : 
1. Possible de créer l'interface utilisateur avec des éléments uniques (composants) réutilisables. 
2. Typescript apporte avec lui ses fonctions fléchées, async/await, syntaxe de classe, etc.
3. TypeScript se compile en JavaScript, ce qui facilite le processus de codage grâce à ses services de navigation et de refactoring améliorés.
4. Le framework prend en charge les tests unitaires et d’intégration
5. Fournit des solutions prêtes à l'emploi pour la communication avec le serveur, le routage au sein de l’application, etc.
6. Hautes performances - Le support universel d'Angular permet de rendre les applications sur un serveur, et Google a déjà créé un ensemble d'outils à cet effet.
7. Multiplateforme (Windows, macOS, linux) et compatible avec plusieurs navigateurs (comme Chrome, Firefox, …)
8. L'équipe Angular rafraîchit constamment son framework avec des composants Material Design.

<u>```Inconvénients```</u> : 
1. Difficulté d'apprentissage – les débutants doivent couvrir un ensemble de choses lors de l'apprentissage d'Angular, comme les composants, les modules, l'injection de dépendances, ...
2. Complexité d'Angular - Malgré la structure basée sur le Web, difficile de gérer les composants : ex. : les développeurs doivent avoir plusieurs fichiers pour un composant Angular et maintenir les interfaces du cycle de vie des éléments.
3. La documentation du CLI est mal décrite
4. Nombre limité d'options de référencement et la faible accessibilité pour les robots d'exploration des moteurs de recherche

### Flutter (1)(9)(20)(21)(22)

<u>```Langage```</u> : Dart (langage de programmation unique)

<u>```Description```</u> : 
Flutter est la boîte à outils d'interface utilisateur de Google permettant de créer des applications compilées en mode natif pour le mobile, le web et le bureau à partir d'un seul code. Flutter est doté d'un moteur de rendu de widgets en 2D qui fonctionne de manière cohérente avec Dart Framework et affiche l'interface utilisateur dans le canevas fourni par la plateforme. <br><br>
Flutter se compose de 2 parties principales ; d’une part, on peut retrouver un SDK (Software Development Kit) qui est donc une collection d'outils qui vont aider à développer des applications. D’une autre part, on retrouve un Framework qui est une collection d'éléments d'interface utilisateur réutilisables (boutons, entrées de texte, curseurs, etc.) qu’il est possible de personnaliser pour nos propres besoins. <br>
Pour développer avec Flutter, il faut utiliser langage de programmation appelé Dart. Ce langage ressemble à du Java/C++.

<u>```Avantages```</u> :
1. Développement multiplateformes (Android, iOS, Linux, Mac, Windows, Google Fuchsia, et le Web) 
2. Dû au développement multiplateforme, cela permet un gain de temps car utilisation de la même base de code et une réduction des coûts
3. Documentation détaillée et communauté
4. Disponibilité des plugins - Cela permet aux développeurs d'avoir accès à d'autres bibliothèques JS natives. 
5. Tous les 3 mois environ, une nouvelle version stable de Flutter est publiée - il s'améliore donc constamment pour répondre aux besoins des développeurs, mais reste stable tout de même 
6. Flutter propose un vaste ensemble de widgets, qui correspondent étroitement à la spécification Material Design. Le catalogue de widgets de Flutter comprend également les widgets Cupertino, qui sont des répliques haute-fidélité de tous les composants d'interface utilisateur présents sur iOS. <br> Également possible de créer ses propres widgets, pour plus de personnalisation


<u>```Inconvénients```</u> : 
1. Nouveau donc peut être moins de features que les autres frameworks, pour l’instant
2. Apprendre un nouveau langage - Dart 
3. Certains composants ne sont disponibles que pour iOS ou Android mais pas pour les 2
4. Toujours en développement et mises à jour continues


# Backend
# Framework CSS

### Bootstrap (4)(23)

<u>```Description```</u> : Bootstrap est un framework de développement web gratuit et open-source. Il est conçu pour faciliter le processus de développement de sites Web réactifs et axés sur le mobile en fournissant une collection de syntaxes pour les modèles de conception. Il permet, en d’autres termes, d’aider les développeurs Web à créer des sites Web plus rapidement, car ils n'ont pas à se soucier des commandes et fonctions de base. <br> Il se compose de scripts HTML, CSS et JS pour diverses fonctions et composants liés à la conception Web. <br>
Bootstrap est l’un des frameworks CSS les plus utilisés actuellement. 

<u>```Avantages```</u> : 
1. Bibliothèques de ressources intégrées (ex. : mises en page de sites Web, des modèles de sites Web, des thèmes Bootstrap, des panneaux d'administration et une collection massive de composants d'interface utilisateur (boutons, des formulaires, des cartes, des barres de progression, des alertes))
2. Design responsive puissant (utilise le système de grid – facile à utiliser)
3. Fait gagner du temps car plein de composants pré-existants
4. Possède une structure de fichiers simple. Ses fichiers sont compilés pour en faciliter l'accès, et leur modification ne nécessite que des connaissances de base en HTML, CSS et JS.
5. Facile à utiliser, bien pour des débutants du web
6. Rend le site web accessible via différents navigateurs (les plus populaires), ce qui permet de réduire le taux de rebond et d'obtenir un meilleur classement dans les résultats de recherche. 

<u>```Inconvénients```</u> :
1. Style web basiques qui se ressemblent si on ne personnalise pas
2. Bootstrap n’étant compatible qu’avec la dernière version des navigateurs populaires, ce n'est pas le cas avec les anciennes versions. Donc l'apparence d’un site Web dépendra entièrement de la diligence des utilisateurs à mettre à jour leur navigateur.
3. Disposer d'un grand nombre de fonctions implique des fichiers de grande taille. Cela peut donc ralentir le temps de chargement du site Web et surcharger le serveur si on ne fait pas attention. 


### Semantic UI (4)(24)(25)(26)

<u>```Description```</u> : Semantic UI est un framework open-source qui utilise CSS et jQuery pour créer de superbes interfaces utilisateur. Il est identique à un bootstrap pour l'utilisation et possède de grands éléments différents à utiliser pour rendre un site Web plus unique. <br>
Semantic UI utilise un HTML convivial, et possède plus de 3000 variables de thématisation et plus de 50 composants d'interface utilisateur. Il est intégré à de de nombreuses bibliothèques tierces, notamment React, Angular, Meteor, Ember et bien d'autres frameworks. <br>
Leur but est de créer des interfaces utilisateur intuitives.

<u>```Avantages```</u> : 
1. Possède beaucoup de composants ainsi que de plugins intégrés, ce qui permet une personnalisation du site plus poussée
2. Noms de classe conviviaux – la sémantique de l’interface utilisateur est très intuitive, cela permet donc de gagner du temps lors de l’apprentissage ainsi que de la mise en pratique
3. Intégration avec pas mal de frameworks Javascript (cités ci-dessus)
4. Mises en page agréables

<u>```Inconvénients```</u> : 
1. Design peu responsive
2. Peu de compatibilité au niveau des navigateurs
4. Soutien limité de la communauté


### Tailwind css (4)(27)(28)

<u>```Description```</u> : Tailwind CSS est un framework CSS de bas niveau, hautement personnalisable, qui offre tous les éléments dont nécessaire pour créer des conceptions sur mesure, sans avoir à se battre pour remplacer les styles imposés. <br>
Tailwind est écrit en PostCSS et configuré en JavaScript, ce qui signifie que vous disposez de toute la puissance d'un véritable langage de programmation au bout des doigts.

<u>```Avantages```</u> : 
1. Très responsive - chaque utilitaire de Tailwind est livré avec des variantes responsives, ce qui permet de créer très facilement des interfaces réactives sans avoir à recourir à des CSS personnalisés.
2. Classes d'utilitaires (plutôt que des composants d’interface utilisateur pré-stylisés), ce qui permet de créer des sites Web personnalisés.
3. Possible de créer des composants réutilisables 
4. Possède des noms de variables significatifs, ce qui permet d’être plus facile à apprendre et mettre en pratique
5. PurgeCSS est extrêmement facile à configurer. Il est ainsi possible de supprimer les classes CSS inutilisées et réduire la taille des fichier de style.

<u>```Inconvénients```</u> :
1. Difficile à utiliser si pas d’expérience avec les classes utilitaires 


### Chakra UI (29)(30)(31)

<u>```Description```</u> : Chakra UI est une bibliothèque basée sur des composants. Elle est composée de blocs de construction de base qui peuvent aider à construire le front-end d’une application web. <br>
Elle est personnalisable et réutilisable, et elle prend en charge ReactJs, ainsi que d'autres bibliothèques. <br>
Sa simplicité, son accessibilité, sa modularité le rendent plus performant. <br>

<u>```Avantages```</u> : 
1. Facilement personnalisable, possible d’ajuster les conceptions facilement chaque fois que nécessaire, autant le style que le comportement des composants utilisés
2. Chakra UI dispose de différents composants pratiques qu’il est possible d’utiliser pour les tâches de style fréquentes.
3. Prend en charge le mode sombre (ce qui est une caractéristique de plus en plus utilisée de nos jours)
4. Chakra UI est facilement accessible

<u>```Inconvénients```</u> :
1. Impossible de styliser certains composants (comme les switchs, les cases à cocher et certains autres composants)


# Base de données
# Serveurs

### Apache (6)(32)(33)

<u>```Description```</u> : Le serveur HTTP Apache est un serveur web gratuit et open source développé par Apache Software Foundatio. Apache a connu une croissance fulgurante pour devenir l'un des serveurs web les plus populaires et les plus utilisés, alimentant plus de 37 % de tous les sites web.
Apache est écrit en langage C et est un serveur web hautement personnalisable grâce à ses tonnes de modules qui étendent les fonctionnalités du serveur web. 
Apache offre également un support d'hébergement virtuel qui vous permet d'héberger plusieurs domaines ou sites Web. En configurant des hôtes virtuels, un seul serveur peut héberger plusieurs domaines en toute simplicité et sans aucune complexité. Vous pouvez avoir exemple.com, exemple.edu, exemple.info et ainsi de suite.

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


### Nginx (6)(34)

<u>```Description```</u> :
Nginx est un serveur web opensource robuste et performant qui fait également office d'équilibreur de charge, de proxy inverse, de serveur proxy IMAP/POP3 et de passerelle API. Développé à l'origine par Igor Sysoev en 2004, Nginx a gagné en popularité pour dépasser ses rivaux et devenir l'un des serveurs Web les plus stables et les plus fiables.
Nginx tire sa notoriété de sa faible utilisation des ressources, de son évolutivité et de son haut niveau de concurrence. C'est le serveur Web le plus idéal pour l'hébergement de sites Web à fort trafic.
Actuellement, Nginx détient une part de marché de 31 % de tous les sites Web hébergés. 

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


### Caddy (6)(35)

<u>```Description```</u> : Écrit en Go, Caddy est un serveur web multiplateforme rapide et puissant qui peut également faire office de proxy inverse, d'équilibreur de charge et de passerelle API. Tout est intégré sans aucune dépendance.
C'est un serveur Web idéal pour exécuter des applications écrites en GO et il offre une prise en charge complète d'IPv6 et de HTTP/2 pour permettre des requêtes HTTP rapides.
Caddy a une très petite part de marché et selon W3techs, il ne représente que 0,05% de la part de marché.

<u>```Avantages```</u> : 
1. Prend en charge le protocole HTTPS (activé par défaut) et s'occupe facilement du renouvellement des certificats SSL/TLS (se fait automatiquement).
2. prend également en charge l'hébergement virtuel, la technologie WebSockets avancée, la réécriture et la redirection d'URL, la mise en cache et le service de fichiers statiques avec compression, ainsi que le rendu markdown.
3. Supporte une variété de plateformes (Windows, Mac, Linux, Android, ARM, …)
4. L'absence de dépendances augmente sa portabilité à travers diverses distributions sans aucun conflit dans les bibliothèques.
5. Peut être contrôlé via une API

<u>```Inconvénients```</u> : 
1. Ne convient pas aux projets complexes qui nécessitent d'autres paramètres que ceux par défaut

# Git flow