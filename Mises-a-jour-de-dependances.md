# Mises à jour de dépendances

## Renovate

Le fichier `renovate.json` configure Renovate :

- planification : avant 9 h le lundi ;
- pas de fusion automatique ;
- au plus 3 PR ouvertes à la fois, et 1 PR par heure ;
- les PR portent les labels `dependencies`, avec `dev` ou `production` selon le type ;
- les mises à jour de `.github/` sont ignorées.

## Attention

Le README indique une mise à jour « chaque lundi à 10 h » via PR. Cet horaire ne correspond pas à la planification de `renovate.json` (avant 9 h). Vérifier quel outil crée ces PR avant de modifier l'un ou l'autre.

## Procédure

1. Relire chaque PR : aucune fusion automatique n'est activée.
2. Lancer `npm ci` puis `npm run build` pour les changements du pipeline Node.
3. Fusionner une PR à la fois, pour isoler les régressions.
