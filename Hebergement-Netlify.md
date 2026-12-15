# Hébergement Netlify

Le site dispose d'une partie hébergée sur Netlify, en complément de GitHub Pages.

## Fonctions

Le dossier `netlify/functions/` contient :

- `track.mts` : enregistrement des visites ;
- `stats.mts` : lecture des statistiques, appelée par `stats.html` via `/api/stats`.

Les données sont dans la base décrite sur [Base de données](Base-de-donnees). L'URL de l'API est codée en dur dans `stats.html` : la modifier si le site Netlify change.

## Configuration

`netlify.toml` ne contient actuellement qu'un commentaire. Le fichier rappelle que les vérifications de liens doivent aussi être retirées manuellement dans l'interface Netlify, si elles y sont installées.

## Points de vigilance

- Ne pas stocker les identifiants de base de données dans le dépôt.
- Vérifier les fonctions après chaque changement de schéma.
