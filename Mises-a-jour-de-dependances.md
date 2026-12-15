# Mises à jour de dépendances

## Dependabot

Les mises à jour sont proposées par **Dependabot** (configuration : `.github/dependabot.yml`) :

- écosystèmes : `github-actions` et `npm` ;
- planification : chaque lundi à 09 h (Europe/Paris) ;
- les PR portent le préfixe `chore(deps):`.

## Renovate

Le fichier `renovate.json` est présent, mais aucune PR Renovate n'a été trouvée récemment. Renovate semble donc inactif. Décider s'il faut le supprimer ou l'activer, pour éviter deux outils concurrents.

## Procédure

1. Relire chaque PR : les fusions ne sont pas automatiques.
2. Pour les changements du pipeline Node, lancer `npm ci` puis `npm run build`.
3. Fusionner une PR à la fois, pour isoler les régressions.
