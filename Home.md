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

## Modèle d'habilitation Gandalf

1.  **Roles :**
    Ils sont définis simplement par leur nom. Des exemples de rôles possibles sont _Administrator_, _ScrumMaster_, _ProductOwner_, _DEV_, _OPS_, etc.). Gandalf ne fixe pas les rôles utilisables mais propose un ensemble de rôles par défaut (restant à fixer). Les utlisateurs disposant des droits suffisant peuvent renommer / ajouter / supprimer (sauf les rôles par défaut) des rôles.

2.  **Actions:**
    Elles sont définies simplement par leur nom. Un exemple d'action possible est _execute_. Gandalf ne fixe pas les actions utilisables mais propose un ensemble d'actions par défaut (restant à fixer). Les utilisateurs disposant des droits suffisant peuvent renommer / ajouter / supprimer (sauf les actions par défaut) des actions.

3.  **Effects:**
    L'application des habilitations permet de statuer sur les requêtes d'habilitations sous la forme d'une acceptation _allow_ ou d'un rejet _deny_.

4.  **Objects:**
    Il s'agit des ressources Gandalf sur lesquelles s'appliquent les habilitations. Typiquement, il s'agit des commandes, des événements, des topics, des connecteurs, etc. Les objects sont organisés sous forme de **DAG** (**D**irected **A**cyclic **G**raph). Le nom des objets et leur position dans le graphe peuvent évoluer avec le temps.

5.  **Subjects:**
    Il s'agit des entités ou ensemble d'entités qui peuvent être considérées comme à l'initiative d'une action sur un objet. Il peut s'agir d'un utilisateur (ou compte technique) particulier, d'un groupe d'utilisateur, d'une équipe, d'un service ou d'unbe entité de l'entreprise, etc. Les subjects sont organisés sous forme de **DAG** (**D**irected **A**cyclic **G**raph). La hiérarchie des Subjects permet de représenter et prendre en compte l'organisation traditionnelle de l'entreprise. Le système d'habilitation doit en tenir compte.
    Le nom des subjects et leur position dans le graphe peuvent être remis en cause et donc évoluer avec le temps.

6.  **Domains:**
    Il s'agit d'identifier les applicatifs sur lequels les sujets peuvent disposer d'un rôle leur permettant d'agir. Il peut s'agir d'une filière métier, d'un service, d'une application, d'une sous-application, d'un micro-service, etc. Les domaines sont organisés sous forme de **DAG** (**D**irected **A**cyclic **G**raph). Le nom des subjects et leur position dans le graphe évoluent naturellement avec le temps. Le système d'habilitation doit en tenir compte.
    Afin de traiter uniformament les deux types d'habilitations (RBAC classique et RBAC utilisant la notion de domaine, nous définissons un domaine 'racine', nommé par exemple par la chaîne vide et qui est parent de tous les domaines. Il permet de définir et de manière uniforme les habilitations de mode RBAC classique et les habilitations en mode RBAC avec domaines.

7.  **Assignments:**
    La définition d'une politique d'habilitation passe par l'assignation de rôles aux utilisateurs ou, plus généralement aux sujets. Afin de prendre en compte la hierarchie de domaine et les organisations agiles, une assignation se traduit par un triplet **G(_s_, _r_, _d_)** qui signifie que le sujet _s_ (et par héritage tous ses sous-sujets de _s_, possède le rôle _r_ pour le domaine _d_. Ainsi l'assignation **G(_Tom_, _ProductOwner_, _Shoset_)** exprime que l'utilisateur _Tom_ est product owner dans le périmètre du produit _Shoset_.
    Nous choisissons de traiter de la même manière les habilitations "classiques" (qui n'utilisent pas la notion de domaine) en utlisant le domaine 'racine'.

8.  **Permissions:**
    Les permissions définissent la politique d'habilitation à respecter. Une permission est un quadruplet **P(_r_,_d_,_o_,_a_) = _e_** qui exprime que si un sujet dispose du rôle _r_ sur le domaine _d_ (ou un sous-domaine de _d_), l'action _a_ sur l'objet _o_ (ou sur un sous-objet de _o_) lui est permise si _e_ a pour valeur _'allow'_ ou lui est interdit si _e_ a pour _'deny'_.

    *   Règle d'habilitation dans le mode _organisation legacy_ : il s'agit d'une habilitation RBAC classique qui utilisera le domaine racine, par exemple : **P(_admin_unix_, _""_, _commande_reboot_, _execute_) = _allow_**.
    *   Règle d'habilitation dans le mode _organisation agile_ : il s'agit d'une habilitation RBAC avec domaine utilisant typiquement un rôle DevOps, par exemple : **P(_DEV_, _gandalf_, _commande_commit_, _execute_) = _allow_**.
9.  **Requests:**
    Les requêtes correspondent à une interrogation du moteur d'habilitation. Les requêtes sont systématiquement émises afin de valider, au niveau des routeurs des connecteurs, la transmission à l'un de ses workers d'un message ou à l'inverse pour valider la demande d'accès d'un worker à un message.
    Les requêtes sont des quadruplets **R(_u_, _d_, _o_, _a_)** avec :

    *   _u_ le user identifié par le token du message,
    *   _d_ le domaine applicatif identifié dans le message,
    *   _o_ l'objet ou le type d'objet auquel correspond le message
    *   _a_ l'action auquel correspond le message
10.  **Resolution:**
    La résolution est l'action réalisée par le moteur d'habilitation lorsque lui est soumis une requête. La résolution se conclue par un résultat _allow_ ou _deny_. Fonction _Enforce()_

## Moteur d'habilitation

Pseudo Code :

```python
def enforce(subjectName, domainName, objectName, action constant.Action):
  # Step 1 : récupérer le sujet, le domain et l'object
  ...

  # Step 2 : récupérer tous les ancêtres du sujet, de l'objet et du domain
  ...

  # Step 3 : récupérer toutes les assignations pour les ancêtres de subjectName
  ...

  # Step 4 : récupérer toutes les permissions pour les ancêtre de objectName pour l'action donné
  ...

  # Step 5 : récupérer tous les effets qui s'appliquent
  effects = []
  for assign in assignments:
    for permission in permissions:
      if assign.role != permission.role:
        continue
      if assign.domain ancestor of domain and permission.domain ancestor of domain:
        effects.append(permission.effect)

  # Step 6 : gérer les différents cas (whitelist)
  if len(effects) == 0:
    return Deny

  for elem in effects:
    if elem == Deny:
      return Deny

  return Allow
```