# Modèle d'habilitation MIA

Parce qu'une photo vaut mieux qu'un long discours. Voici la représentation en mémoire de tous les objets qui sont définis par la suite :

![Représentation en mémoire](https://taiga.orness.com/media/attachments/7/a/4/7/1da5cd913316f06a79398295bb51f721c6650e50037d273482cb55f92233/jesuis_graph_mem.svg)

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
