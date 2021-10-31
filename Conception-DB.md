# Conception DB

Nous possédons actuellement 5 tables ;
* La table **```GRADE```**, qui contient les différents grades existants
* La table **```COLOR```**, qui contient les différentes couleurs pouvant représenter un grade
* La table **```PERMISSION```**, qui contient les différents accès par grade par caméra
* La table **```CAMERA```**, qui contient les différentes caméras existantes
* La table **```MEMBRE```**, qui contient les différents membres reconnaissables via les caméras


Schéma de la base de données :

![DB schema](https://github.com/ikramjaujate/ProjetIntegration/blob/main/Resources/SchemaDB7.PNG)

Nous aurons également une autre base de données, anonymisée. Pour l'instant, nous avons décidé que la table anonymisée pointerait sur la table non anonymisée, plutôt que d'être une copie de cette dernière, mais cette décision peut encore évoluer.