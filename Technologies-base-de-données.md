
## BASES DE DONNÉES

### SQL ou No-SQL

Parmi les avantages du SQL : 
```
Plus de support et une plus grande variété d'outils car il est sur le marché depuis plus longtemps
Il est utile pour gérer et récupérer des données
Il permet d'ajouter d'autres serveurs SQL, par exemple une personne peut accéder à la base de données d'une autre personne.
```

Les inconvénients de SQL sont les suivants : 
```
Il n'est pas flexible (avant de saisir des objets, il faut les valider correctement)
Plus la base de données est complexe, plus elle nécessite de traitement, ce qui peut se refléter dans les performances et la consommation de ressources.
```

Connaissons maintenant certains des avantages des bases de données NOSQL : 
```
Elles permettent une grande extensibilité (aide à réduire la charge de travail)
Sont flexibles à différents types de données
Les données doivent se conformer au type de données défini
```

Certains inconvénients : 
```
L'intégrité des données est affectée par un mauvais support
Moins de sécurité lors de l'exécution des requêtes
Pas de standardisation, dans la plupart des cas une mauvaise compatibilité avec les bases de données SQL, presque toute la maintenance doit être faite par console car il y a peu d'outils.
```

> Dans notre projet, le meilleur choix serait l’utilisation d’une DB SQL, car c’est un projet dans lequel le volume de données n'augmentera pas rapidement et les besoins de notre projet peuvent être satisfaits sur un seul serveur. 


### PostgreSQL

Nous avons choisi la base de données PostgreSQL. Voici quelques avantages :

| **Avantages**  | **Inconvénients** |
| ------------- | ------------- |
| C'est Open Source la plus avancée du monde | Moins rapide que mySQL puisque ce dernier est rapide pour le charges de travail pour den lecture  |
| Documentation est facile à trouver  | Aucun du groupe n'est familier avec. |
| Possède plusieurs fonctionnalités tels que extensible et conforme au norme  | Étant crée pour des environnements avec des gros volumes de donnée, il peut sembler plus lent.  |
| Compatibilité avec plusieurs languages tel que Pyhton, PHP... |Moins populaire mySQL  |
| pgAdmin qui est un outil graphique avec lequel on peut gérer notre base de donnée  | |
| Gère bien la concurrence, ce qui veut qu'il protège l'intégrité des données au niveau des transactions  | |
| Il utilise le language standard SQL | |
| Utilisé par des entreprises telles que **Apple** , **Facebook**, **...**||