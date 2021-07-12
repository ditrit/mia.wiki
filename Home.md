==# No English Version #==  
==# At the time of writing, this project was owned and operated by a French company called Orness. The documentation was therefore written in French. Don't hesitate to translate! #==

# MIA

Ce projet se situe comme un sous-projet du projet Gandalf, mais la plus-value apportée en a fait un projet à part.

## Besoin

Disposer d'une solution la plus simple possible mais qui permette de gérer les droits d'accès aux différents ressources manipulées par un système complexe (comme Gandalf) en fonction des rôles affectés aux utilisateurs, des périmètres applicatifs sur lesquels ils peuvent agir et de l'organisation de l'organisme qui l'utilise.

*   Fonctionnalités attendues :
    *   **RBAC classique** relatif à une organisation traditionnelle d'entreprise (les _'administrateurs'_ de l'équipe _'serveur'_ de l'entité _'infrastructure'_ peuvent effectuer des actions d'administration sur toutes les ressources de type serveur).
    *   **RBAC étendu avec la notion de domaine** pour prendre en compte une organisation agile par domaine applicatif (le _'product owner'_ de la feature team relative au produit _'Toto'_ peut gérer une release.
    *   Possibilité de mixer les deux modes de sorte à supporter l'une, l'autre et toute étape intermédiaire dans le cadre d'une trajectoire de transformation entre :
        *   une organisation classique _legacy_ où les équipes sont spécialisées par capacités sur le SI plutôt que par produit (équipes d'infra, équipes middleware, équipes sécurité, etc.) et
        *   une organisation agile / DevOps où les équipes sont plutôt organisées, responsables et autonomes par domaines applicatifs.
    *   Le système d'habilitation doit prendre en compte la notion de **hiérarchie** et d'**héritage** :
        *   Au niveau des **domaines applicatifs** ;
        *   Au niveau des **ressources** ;
        *   Au niveau des **sujets** (utilisateurs, groupes, équipes, entités d'organisation, etc.).
    *   Les rôles qui sont affectés aux utilisateurs doivent pouvoir être des rôles classiques (_Administrateur_, _Opérateur_, etc.) ou des rôles DevOps (_ScrumMaster_, _ProductOwner_, etc.)
    *   Les actions et les rôles doivent pouvoir être évolutifs mais pas de nécéssité qu'ils soient hiérarchiques.
    *   Principe de liste blanche et priorité des permissions négatives.


## Solution identifiée :

*   La recherche d'un framework existant permettent de traiter les différents cas d'usage a permis, dans un premier temps, de retenir [Casbin](https://casbin.org/) dont le modèle PERM permet de répondre à l'ensemble des besoins explicités par Gandalf. Cependant l'expérimentation a rapidement fait apparaître les limitations des implémentations existantes qui ne permettent pas de l'utiliser dans Gandalf. Le principe d'une reprise et adaptation du framework C_asbin_ (possible puisqu'il s'agit d'un framework open-source) est apparue comme trop ambitieuse et complexe par rapport à la création d'un modèle et d'un moteur dédié aux besoins strictes de Gandalf.