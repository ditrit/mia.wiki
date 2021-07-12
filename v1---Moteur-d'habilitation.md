# Moteur d'habilitation MIA

La fonction enforce respecte le modèle mathématique suivante:

![Enforce](https://github.com/ditrit/mia/blob/40bb4a3f91058c36d1343d32e11dfeece028e14b/.github/wiki/imgs/enforce.png)

Pseudo Code (en Go):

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