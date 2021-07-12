# MIA v2 Workshop

MIA a une version fonctionnelle. Celle qui est actuellement sur master. Néanmoins après discussion avec Xavier, on s'est rendu compte de certains points qui n'avaient pas été assez clair, et il faudrait donc revenir dessus pour une v2\. Voici les différentes features qu'il faudrait revoir et/ou implémenter

## Le système de DAG

En l'état actuel, les sujets, les domaines et les objects sont disposés en DAG. Or il est faudrait adopter la structure suivante :

*   Sujets <- Architecture en DAG
*   Domaines <- Architecture en Arbre
*   Objets <- Architecture en Arbre

De plus, les domaines peuvent avoir le même nom, ils sont donc caractérisés par leur chemin depuis le noeud root, ce qui n'est pas le cas pour les objets. Ainsi, la caractérisation est différente selon le type :

*   Sujets <- nom unique
*   Domaines <- chemin unique
*   Objets <- nom unique

Ces changements impliquent des vérifications lors de la modification de la topologie du graphe d'architecture.

## Enforce Domain priority

Pour une demande d'habilitation, on récupère toutes les effets qui s'appliquent sur la ressource demandée, et on applique l'algorithme suivant :

Si il n'y a pas d'effets, on refuse
Si il y a au moins un effet DENY, on refuse
Sinon, on accepte

Or le système d'habilitation doit être soumis à un système de réécriture, à savoir, si un domaine a un DENY mais qu'un sous-domaine a un ALLOW explicit, ce domaine devrait avoir accès.

De plus, avec le système d'arbre présenté dans le point précédent, on aurait juste à remonter l'arbre et à récupérer le premier effet que l'on croise (vu que tout ceux du dessus seront réécrits).

## Backup

La backup est une feature qui dépend également du reste de Gandalf.

## Enforce Cache

On peut cacher 2 choses :

*   Cache des requêtes récurrentes : on ne va pas recalculer des requêtes qui ont déjà été faites.
*   Cache des données : on garde les données en local tant qu'il n'y a pas eu de changements. Et on recharge au premier changement.

## Graphviz

Faire une représentation graphique de l'architecture déployé dans un .dot. Cela sera toujours utile pour debugger ou pour qu'un utilisateur comprenne l'architecture qu'il a déployé.