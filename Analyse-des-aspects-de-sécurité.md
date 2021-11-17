## Premier test de la sécurité web

<details>

Un premier test a été réalisé afin de voir ce qui avait déjà été mis en place et ce qu'il manque à la sécurité de notre application web. Grâce au site Immuniweb, nous découvrons ceci : 

![Première Analyse Sécurité](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/webSecurityTest1.png)

Comme indiqué, aucune *politique de confidentialité* n'a été trouvée sur le site, aucun *WAF* (Web Application Firewall) n'est mis en place, certains *headers HTTP* sont manquants/mal configurés ainsi que le *CSP* (Content-Security-Policy).

Lors de cette analyse sécurité, le protocole HTTPS avait déjà été mis en place (certificat SSL) et le VPS est protégé avec Fail2ban.

</details>

## Mis en place

<details><summary>TLS</summary>
Le protocole TLS, également nommé SSL/TLS, a introduit le chiffrement des contenus envoyés. Pour s’en tenir à la comparaison mentionnée ci-dessus, ce chiffrement correspond à une enveloppe scellée que seul le destinataire légitime peut ouvrir. <br>
<br>

TLS signifie `Transport Layer Security` , c’est-à-dire `sécurité de la couche de transport`. Ce terme fait référence à la couche de transport du modèle TCP/IP. Le protocole TLS permet de chiffrer les flux de données sur Internet afin que ces données ne puissent être lues que par les destinataires autorisés
<br>
<br>

> TLS chiffre tout le trafic qui est envoyé sur TCP en utilisant une méthode de chiffrement symétrique.

![](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/ssl.png)
</details>

<details><summary>Hashage des mots de passe</summary>


Dans le cadre de la connexion, nous avons utilisé un hashage sur les mots de passe. Pour faire ceci, nous avons utilisé `bcrypt`.

Une chaîne de hachage bcrypt est de la forme :

![](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/encrypt.png)

</details>

<details><summary>En-têtes de sécurité HTTP</summary><br>

<details><summary>&ensp; Content-Security-Policy</summary><br>

Voici ce qui a été mis en place pour le Content-Security-Policy ainsi qu'une analyse de cette implémentation : 

```js
app.use(function(req, res, next) {
  res.setHeader(
    "Content-Security-Policy",
    "frame-ancestors 'self'; upgrade-insecure-requests;  default-src 'self'; 
script-src 'sha256-taE1esL2Z5EmqZ+029XVYXt4sxKUw336oUN3SAp4XZs=' 'self' 
'report-sample' https://projet.4x4vert.be; style-src 'self' 'sha256-47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU=' 
'sha256-mkh8535AFt6ogczZfol78HZgvhGGEDTCXpPucFH37Jo=' 'report-sample' projet.4x4vert.be; 
object-src 'none'; frame-src 'self'; child-src 'self'; font-src 'self'; connect-src 'self'; 
manifest-src 'self' projet.4x4vert.be; base-uri 'self'; form-action 'self'; media-src 'self'; 
prefetch-src 'self'; worker-src 'self';"
  ),
  next();
});
```

![Analyse CSP implémenté](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/CSPTest.png)


</details>

<details><summary>&ensp; Strict-Transport-Security</summary><br>

```js
app.use(
  helmet.hsts({
    maxAge: 63072000, //2ans
    includeSubDomains: true,
    preload: false
  })
);
```

</details>

<details><summary>&ensp; X-Content-Type-Options</summary><br>

```js
app.use(helmet.noSniff());
```
</details>

<details><summary>&ensp; X-XSS-Protection</summary><br>

```js
app.use(helmet.xssFilter());
```
</details>

<details><summary>&ensp; X-Frame-Options</summary><br>

```js
app.use(
  helmet.frameguard({
    action: "sameorigin",
  })
);
```

➝ Le header X-Frame-Options est remplacé par la directive ```frame-ancestors``` de CSP, mais certains scans s'attendent toujours à trouver ce header ; nous avons donc tout de même configuré ce header, ainsi que la directive du CSP, avec la même valeur.

</details>

<details><summary>&ensp; Referrer-Policy</summary><br>

```js
app.use(
  helmet.referrerPolicy({
    policy: ["strict-origin-when-cross-origin"]
  })
 );
```
</details>

<details><summary>&ensp; X-Powered-By</summary><br>

```js
app.use(helmet.hidePoweredBy());
```
</details>

<details><summary>&ensp; Permission Policy</summary><br>

```js
app.use(permissionsPolicy({
  features: {
    fullscreen: ['self']
  }
}));
```
</details>

<details><summary>&ensp; Expect-CT</summary><br>

```js
app.use(expectCt({ maxAge: 123 }));
```
</details>

</details>

<details><summary>WAF - AFAIRE</summary><br>
</details>

<details><summary> Limitation du body payload - AFAIRE</summary><br>

```js
app.use(express.json({ limit: '10kb' }));
```
</details>

<details><summary> Limitation des requêtes utilisateurs - AFAIRE</summary><br>

Afin de réaliser ceci, on peut installer le *rate-limit* avec ```npm install express-rate-limit``` puis on le configure comme suivant : 

```js
limit = rateLimit({
   max: 100,// max requests
   windowMs: 60 * 60 * 1000, // 1 Hour
   message: 'Too many requests' // message to send
});
app.use('/routeName', limit); // Setting limiter on specific route
```

</details>


<details><summary>Raspberry/VPS</summary><br>

Afin de sécuriser au mieux la connexion SSH, nous avons mis en place : 
## Connexion
1. Sécurisation via clé SSH
1. Empêcher la connexion en root
1. Empêcher la connexion via mot de passe
1. Installation d'un fail2ban

## Firewall

Nous avons également mis en place un firewall sur notre vps.
Différentes règles ont été introduite afin de sécurisé au mieux notre vps

![firewall](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/firewall.png)
</details>

<details><summary>Reverse Proxy</summary><br>

Un reverse-proxy est un intermédiaire de communication réseau permettant de transmettre une requête au serveur cible en fonction du nom de domaine de cette requête.

Dans notre cas, nous allons utitliser CADDY
## Caddy :
Il s'agit d'un serveur web utilisé en tant que reverse-proxy et gestionnaire des certificats https. 
> Il expose les ports 80 et 443
 
</details>

<details><summary> Configurer xss-clean - AFAIRE</summary><br>

Afin de réaliser ceci, on peut installer le *xss-clean* avec ```npm install xss-clean``` puis on le configure comme suivant : 

```js
// Data Sanitization against XSS
app.use(xss());
```

</details>


<details><summary>Sécurisation database</summary><br>

Afin de sécuriser la base de donnée, nous avons mis en place plusieurs chose : 

## Création d'un utilisateur

> L'utilisateur créer a un nom et mot de passe généré alléatoirement. 
> L'utilisateur dispose uniquement des droits sur les tables de la base de donnée 'ProjetIntegration'
![utilisateur](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/database-users.png)
> L'utilisateur dispose des droits minimaux sur les tables
> L'utilisateur ne peut pas DROP les tables ni supprimer la base de donnée
![tabes](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/database-table.png)
## Sécurisation des ports

> Les ports de la base de donnée ne sont pas exposés. De ce fait, elle n'est pas accessible de l'extérieur.

## Protection contre les attaques d'injection

> La base de donnée est protégée contre les injections SQL.
 
</details>


<details><summary>Isolation des services</summary><br>

Afin d'isoler au mieux notre VPS, nous avons mis en place plusieurs sécuritées

## Firewall :
> Il s'agit d'un firewall présent sur OVH. Nous pouvons autoriser et refuser des connexions spécifiques.

## FAil2Ban

> Il s'agit d'un service s'installant sur le vps. Celui-ci blackliste une adresse IP si celle-ci se trompe plusieurs fois lors de la connexion.

## Sécurisation du SSH

Afin de sécuriser au mieux le SSH, nous avons : 
1. Désactiver la connexion en root
1. Désactiver la connexion via mot de passe
1. Activer la connexion via clé SSH

</details>

## Explication

<details><summary>En-têtes de sécurité HTTP ([[7|https://www.keycdn.com/blog/http-security-headers]])</summary><br>

Les en-têtes de sécurité HTTP permettent d'indiquer au navigateur comment se comporter lorsqu'il traite le contenu d'un site Web. <br>
Certaines en-têtes sont importantes à mettre en place. <br>

<details><summary>&ensp; Strict Transport Security ([[1|https://https.cio.gov/hsts/]])([[5|https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security]])([[6|https://hstspreload.org/]])([[7|https://www.keycdn.com/blog/http-security-headers]])([[10|https://thomasgriffin.com/enable-http-strict-transport-security-hsts-wordpress/]])</summary>

❌ **MENACE** : Si un site Web accepte une connexion via HTTP et se redirige vers HTTPS, les visiteurs peuvent d'abord communiquer avec la version non cryptée du site avant d'être redirigés. Cela crée une opportunité pour une attaque de type ```man-in-the-middle``` (rediriger un visiteur vers un site malveillant plutôt que la version sécurisée du site d'origine).

✅ **SOLUTION** : L'en-tête HTTP ```Strict Transport Security``` (HSTS) informe le navigateur qu'il ne doit jamais charger un site en utilisant HTTP et qu'il doit automatiquement convertir toutes les tentatives d'accès au site en utilisant HTTP en requêtes HTTPS. <br><br>

#### Paramètres existants :
* ```max-age=<expire-time>``` : temps (en secondes) pendant lequel le navigateur doit se souvenir qu'un site ne peut être consulté qu'en utilisant HTTPS. <br>
* ```includeSubDomains Facultatif``` : Si paramètre spécifié, cette règle s'applique également à tous les sous-domaines du site. <br>
* ```preload Facultatif``` : Permet d'ajouter le site à une liste de domaines préremplie, ce qui permet d'éviter le site d'être vulnérable aux attaques MITM (man-in-the-middle) lors de la première visite d'un visiteur (ce qui est le cas si ce paramètre n'est pas précisé). Ce paramètre doit être mis sur le domaine principal, et pas un sous-domaine. <br>

_Recommandé : la politique HSTS inclut tous les sous-domaines (<u>includeSubDomains</u>), indique une volonté d'être "préchargée" (<u>preload</u>) dans les navigateurs, et a une durée d'au moins un an (<u>max-age=31536000</u>), ou encore mieux, deux ans._

➝ Un domaine indique aux navigateurs qu'il a activé le HSTS en renvoyant un en-tête HTTP sur une connexion HTTPS.

***

</details>

<details><summary>&ensp; X-Content-Type-Options ([[2|https://developer.mozilla.org/fr/docs/Web/HTTP/Headers/X-Content-Type-Options]])([[7|https://www.keycdn.com/blog/http-security-headers]])([[11|https://webhint.io/docs/user-guide/hints/hint-x-content-type-options/]])([[12|https://www.keycdn.com/support/what-is-mime-sniffing]])</summary><br>

❌ **MENACE** : Le reniflage MIME est une technique utilisée par certains navigateurs Web pour examiner le contenu d'une ressource particulière. Le but est de déterminer le format de fichier d'une ressource. (utile dans le cas où il n'y a pas assez d'informations de métadonnées présentes pour une ressource particulière, et donc laissant ainsi la possibilité que le navigateur interprète la ressource de manière incorrecte.)
Le reniflage MIME peut également entraîner une faille de sécurité. Cette vulnérabilité peut être assez dangereuse tant pour les propriétaires de sites que pour les visiteurs. Un attaquant peut exploiter le reniflage MIME pour envoyer une attaque XSS (Cross Site Scripting). 

✅ **SOLUTION** : L'entête ```X-Content-Type-Options``` est un marqueur utilisé par le serveur pour indiquer que les types MIME annoncés dans les en-têtes Content-Type ne doivent pas être modifiées et/ou suivies. Cela permet de se détacher du sniffing de type MIME. 

#### Paramètres existants : 
* ```nosniff``` : Permet de refuser le reniflage MIME (bloque une requête si la destination de la requête est de type <u>"style" et le MIME n'est pas de type text/css</u>, ou <u>"script" et le MIME n'est pas de type JavaScript MIME type</u>, et permet le blocage de la lecture croisée pour les types MIME <u>text/html</u>, <u>text/plain</u>, <u>*/*+json</u>, ou <u>*/*+xml</u> (hors image/svg+xml)). 

_Recommandé : Refuser le reniflage MIME (<u>nosniff</u>)._

***

</details>

<details><summary>&ensp; X-XSS-Protection ([[7|https://www.keycdn.com/blog/http-security-headers]])([[8|https://www.keycdn.com/blog/x-xss-protection]])</summary><br>

❌ **MENACE** : Le cross-site scripting (XSS) est majoritairement un moyen d'injecter du code qui exécutera des actions dans le navigateur de l'utilisateur au nom d'un site web. Cette action peut soit être visible par l'utilisateur, soit elle peut passer inaperçue en arrière plan. 

✅ **SOLUTION** : L'en-tête ```X-XSS-Protection``` est conçu pour activer le filtre XSS intégré aux navigateurs Web modernes. Ce filtre est généralement activé par défaut, mais préciser cette en-tête permet de le renforcer. <br><br>

#### Valeurs possibles 
* ```X-XSS-Protection: 0``` = désactive le filtre XSS
* ```X-XSS-Protection: 1``` = activer le filtre XSS, et si une attaque de type cross-site scripting est détectée, le navigateur va assainir la page, afin d'arrêter l'attaque.
* ```X-XSS-Protection: 1; mode=block``` =  active le filtre XSS, et si une attaque de type cross-site scripting est détectée, le navigateur va empêcher le rendu de la page, afin d'arrêter l'attaque.

_Recommandé : Activer la protection XSS (<u>X-XSS-Protection: 1</u>) et demander au navigateur de bloquer la réponse (<u>mode=block</u>) dans le cas où un script malveillant a été inséré à partir de la saisie de l'utilisateur, au lieu de l'assainir._

***

</details>

<details><summary>&ensp; X-Frame-Options ([[7|https://www.keycdn.com/blog/http-security-headers]])([[13|https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options]])([[14|https://www.justegeek.fr/proteger-son-site-web-avec-len-tete-x-frame-options/]])([[15|https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options]])</summary><br>

❌ **MENACE** : Le  ```click-jacking```, qui consiste à inciter un utilisateur à cliquer sur quelque chose de différent de ce qu'il perçoit. Cela peut donc potentiellement révéler des informations confidentielles ou permettre à des tiers de prendre le contrôle de son ordinateur en le faisant cliquer sur des objets qui ont l'air inoffensifs.

✅ **SOLUTION** : L'en-tête ```X-Frame-Options``` offre une protection contre le click-jacking en empêchant le chargement des iframes sur le site Web en question. La balise iframe est une balise permettant d'afficher sur une page web le contenu d'une autre page. Il serait donc possible pour un pirate d'embarquer la page web qu'il souhaite dans un iframe et d'en modifier le comportement. Ainsi, il pourrait duper l'internaute et récupérer des identifiants et mots de passe par exemple. <br><br>

### Valeurs possibles 

* ```X-Frame-Options: "deny"``` = interdit tout chargement de la page à l'intérieur d'un iframe (même depuis le site même)
* ```X-Frame-Options: "sameorigin"``` = inclusion autorisée seulement si la page appelante possède la même origine (= même domaine, même protocole, même port)
* ```X-Frame-Options: "allow-from <url>"``` = autorise les domaines précisés à inclure la page dans un iframe (directive devenue obsolète car ne fonctionne plus dans les navigateurs modernes)

➝ Cette sécurité n'est assurée que si l'utilisateur qui accède au document utilise un navigateur qui prend en charge X-Frame-Options.

***

</details>

<details><summary>&ensp; Referrer-Policy ([[16|https://searchengineland.com/need-know-referrer-policy-276185]])([[17|https://newbedev.com/http/headers/referrer-policy]])([[18|https://newbedev.com/http/headers/referer]])([[19|https://www.secpoint.com/scan-for-security-headers-enabled.html]])([[20|https://www.addictivetips.com/vpn/change-referer-header-settings/]])</summary><br>

L'en-tête ```HTTP Referrer-Policy``` contrôle la quantité d'informations de référence (envoyées via l'en-tête Referer) à inclure dans les demandes.
L'en-tête de requête Referer contient l'adresse de la page à l'origine de la requête (lorsque l'on suit un lien, cette en-tête possède l'URL de la page qui contient ce lien). Cette en-tête permet donc aux serveurs d'identifier d'où viennent les visiteurs et d'utiliser ces données à des fins d'analyse, de journalisation ou de mise en cache optimisée, par exemple. 

### Valeurs possibles 

* ```Referrer-Policy : no-referrer``` = En-tête Referer entièrement omise, aucune information de référence n'est envoyée
* ```Referrer-Policy : no-referrer-when-downgrade``` = Valeur par défaut ; l'origine + le chemin + la chaîne de requête de l'URL sont envoyés en tant que référent quand le niveau de sécurité du protocole reste le même (HTTP→HTTP, HTTPS→HTTPS) ou s'améliore (HTTP→HTTPS), mais pas envoyé vers des destinations moins sécurisées (HTTPS→HTTP)
* ```Referrer-Policy : origin``` = N'envoye que l'origine du document comme référent (exemple = un document à l'adresse https://example.com/page.html enverra le référent https://example.com/)
* ```Referrer-Policy : origin-when-cross-origin``` = Envoie l'origine + le chemin + la chaîne de requête lors d'une demande de type _same-origin_, mais n'envoie que l'origine du document dans les autres cas
* ```Referrer-Policy : same-origin``` = Un référent sera envoyé pour les origines du même site, mais les demandes d'origine croisée n'enverront aucune information de référent
* ```Referrer-Policy : strict-origin``` = Envoie uniquement l'origine du document en tant que référent lorsque HTTPS→HTTPS, mais ne l'envoie pas lorsque HTTPS→HTTP
* ```Referrer-Policy : strict-origin-when-cross-origin``` = Envoie l'origine + le chemin + la chaîne de requête lors de l'exécution d'une requête a la même origine, envoie uniquement l'origine lorsque HTTPS→HTTPS, et n'envoie aucun en-tête lorsque HTTPS→HTTP
* ```Referrer-Policy : unsafe-url``` = Envoie l'origine + le chemin + la chaîne de requête lors de l'exécution de toute requête, quel que soit le niveau de sécurité

</details>

<details><summary>&ensp; X-Powered-By ([[21|https://headerinspector.com/library/?header=x-powered-by]])</summary><br>

L'en-tête ```HTTP X-Powered-By``` informe le client (navigateur) du logiciel qui "alimente" un serveur web.


La désactivation de cette en-tête réduit la précision de l'empreinte digitale du logiciel du serveur web et ajoute une couche de complexité pour unattaquant, car cela permet d'éviter de donner trop d'informations à ce dernier concernant la technologie utilisée dans le site web.

_Recommandé : désactiver ce header._

</details>

<details><summary>&ensp; Permission Policy - AFAIRE ([[22|https://www.justegeek.fr/mettre-en-place-permissions-policy-len-tete-http-qui-remplace-le-feature-policy/]])([[23|https://www.w3.org/TR/permissions-policy-1/]])([[24|https://www.permissionspolicy.com/]])</summary><br>

L'en-tête ```HTTP Permission Policy``` vise à contrôler (à autoriser ou restreindre) les fonctionnalités des navigateurs qui le prennent en compte lorsqu'ils servent le contenu de notre site. Le but final est d'éviter que des fonctionnalités inutiles pour le site soient exploitées de manière malicieuse. <br>
Cette en-tête est une mise à jour de l'en-tête ```Feature-Policy```.

### Paramètres possibles 

Pour chacun des paramètres ci-dessous, il existe 4 directives possibles ; ```*``` (permettre la fonctionnalité, quelle que soit son origine), ```'self'``` (permettre d'autoriser les fonctionnalités seulement si elles proviennent du même domaine), ```src``` (définir une source pour laquelle la fonctionnalité est activée), et ```()``` (interdire purement et simplement l'utilisation de la fonctionnalité) ; 

* accelerometer
* ambient-light-sensor
* autoplay 
* battery 
* camera
* display-capture
* document-domain
* encrypted-media
* fullscreen
* geolocation
* gyroscope
* layout-animations
* legacy-image-formats
* magnetometer
* microphone
* midi
* notifications
* oversized-images
* payment
* picture-in-picture
* publickey-credentials-get
* push
* speaker
* sync-xhr
* usb
* vibrate
* vr (encore actif, mais déprécié)
* wake-lock
* xr-spatial-tracking

***

</details>

<details><summary>&ensp; Expect-CT ([[7|https://www.keycdn.com/blog/http-security-headers]])([[25|https://docs.report-uri.com/setup/ect/]])</summary><br>

❌ **MENACE** : 

✅ **SOLUTION** : L'en-tête ```Expect-CT``` empêche l'utilisation de certificats émis à tort en permettant aux sites Web de signaler et, éventuellement, d'appliquer les exigences de transparence des certificats. Lorsque cet en-tête est activé, le site Web demande au navigateur de vérifier si le certificat apparaît ou non dans les journaux CT (CT = transparence des certificats) publics.
La CT s'agit d'une exigence selon laquelle tous les certificats émis doivent être enregistrés dans un journal public et vérifiable afin qu'aucun certificat ne puisse exister en secret. Les sites Web doivent prouver que leurs certificats ont été enregistrés dans CT en fournissant des horodatages de certificats signés (SCT). L'en-tête Expect-CT permet de savoir si le site rempli cette obligation.

### Paramètres possibles

* ```max-age``` = nombre de secondes après la réception du champ d'en-tête Expect-CT pendant lesquelles l'agent utilisateur doit considérer l'hôte du message reçu comme un hôte Expect-CT connu
* ```report-uri="<uri>"``` = URI où l'agent utilisateur doit signaler les échecs de Expect-CT - paramètre facultatif
* ```enforce``` = Signale à l'agent utilisateur que la conformité à la politique de CT doit être appliquée (plutôt que de seulement signaler la conformité) et que l'agent utilisateur doit refuser les futures connexions qui violent sa politique de CT - paramètre facultatif


maxAge: 86400,
    enforce: true,
    reportUri: "https://example.com/report",

***

</details>

> Pour vérifier ses en-têtes, on peut utiliser le site [[keycdn|https://tools.keycdn.com/curl]], ou tout simplement aller dans les en-têtes de réponse de Chrome DevTools.

</details>

<details><summary>WAF ([[1|https://www.oracle.com/fr/security/waf-definition-pare-feu.html]])([[2|https://www.cloudflare.com/fr-fr/learning/ddos/glossary/web-application-firewall-waf/]])([[3|https://www.acrosec.jp/what-is-a-waf-used-for/?lang=en]])([[4|https://www.techopedia.com/definition/29828/web-application-firewall-waf]])([[5|https://www.f5.com/services/resources/glossary/web-application-firewall]])([[6|https://fr.wikipedia.org/wiki/Open_Web_Application_Security_Project#Top_Ten_OWASP]])</summary><br>

❌ **MENACE** : les ```attaques DDOS```, les ```malwares```, ou encore les top 10 de l'OSWAP (= liste fondamentale des vulnérabilités applicatives les plus connues, dont entre autres attaques par injection (injection SQL, shell...), ```authentification défaillante``` (casser la gestion de l’authentification et de la session (comme vol de session ou récupération de mots de passe)), ```exposition de données sensibles``` (failles de sécurité liées aux données sensibles (mots de passe, numéros de carte de paiement, données personnelles et nécessité de chiffrer ces données), ```Cross Site Scripting``` (XSS) (injection de contenu dans une page, provoquant des actions non désirées sur une page Web)), entre autres.

✅ **SOLUTION** : Un ```Web Application Firewall``` (WAF) protège le serveur d'applications Web dans le backend des multiples attaques concernant la couche applicative (web).
La fonction du WAF est de garantir la sécurité du serveur Web en analysant/filtrant/surveillant les paquets de requête HTTP / HTTPS et les modèles de trafic. <br>
Le WAF examine chaque demande envoyé au serveur, avant qu’elle n’atteigne l’application, de manière à vérifier que cette demande soit en conformité avec les règles du pare-feu. <br><br>

Autrement dit, le WAF est un bouclier est placé entre l'application web et Internet. Un WAF est un type de proxy inversé qui protège le serveur en faisant passer les clients par le WAF avant d'atteindre le serveur.
Le WAF constitue une première ligne de défense fiable pour les applications.

Il est possible d'implémenter le WAF de 2 manières :
* En software, c'est alors une application qui est installée sur le système d'exploitation 
* En hardware, les fonctionnalités du WAF sont alors intégrées dans une solution d’appliance (= ??)


Un WAF fonctionne grâce à un ensemble de règles souvent appelées **politiques**. Ces politiques visent à protéger l'application contre les vulnérabilités en filtrant le trafic malveillant. <br><br>

➝ Un bon WAF est un WAF pour lequel les politiques peuvent être modifiées rapidement et avec facilité, ce qui permet alors de réagir plus rapidement aux différents vecteurs d'attaque (exemple : lors d'une attaque DDoS, la limitation du débit peut être rapidement mise en œuvre en modifiant les politiques du WAF).

***

</details>

<details><summary> Limitation du body payload ([[1|https://www.futura-sciences.com/tech/definitions/internet-deni-service-2433/]])([[2|https://www.it-swarm-fr.com/fr/node.js/quest-ce-que-body-analyseur-fait-avec-express/825575205/]])([[3|https://itnext.io/make-security-on-your-nodejs-api-the-priority-50da8dc71d68]])</summary><br>

❌ **MENACE** : Les attaques de déni de service ayant pour but de perturber/paralyser le fonctionnement d'un serveur.
 
✅ **SOLUTION** : Limiter le body payload avec un body-parser (analyse les données codées JSON, tampon, chaîne et URL soumises), limiter le nombre de requêtes utilisateur 

***

</details>

<details><summary> Limitation des requêtes utilisateurs ([[1|https://www.futura-sciences.com/tech/definitions/internet-deni-service-2433/]])([[2|https://itnext.io/make-security-on-your-nodejs-api-the-priority-50da8dc71d68]])</summary><br>

❌ **MENACE** : Les attaques de déni de service ayant pour but de perturber/paralyser le fonctionnement d'un serveur.
 
✅ **SOLUTION** : Limiter le nombre de requêtes utilisateur, une fois le nombre de requêtes épuisé, on peut le bloquer pendant un certain temps.

</details>

<h6>Toutes les sources concernant la sécurité peuvent être retrouvées sur cette [[page-ci|https://github.com/ikramjaujate/ProjetIntegration/wiki/Sources#sources-s%C3%A9curit%C3%A9]].</h6>


## Second test de l'application web (16/11/2021)

<details>

Une fois la sécurité de l'application web corrigée (voir les points ci-dessus), nous avons relancé un test sur le même site (Immuniweb), nous pouvons voir que la sécurité de notre application a bien été améliorée : 
![Seconde Analyse Sécurité](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/webSecurityTest2.png) 

</details>