# Hébergement Netlify

Le site dispose d'une partie hébergée sur Netlify, en complément de GitHub Pages.

## Fonctions

Le dossier `netlify/functions/` contient :

- `track.mts` : enregistrement des visites ;
- `stats.mts` : lecture des statistiques.

Les données sont dans la base décrite sur [Base de données](Base-de-donnees).

## Configuration

`netlify.toml` ne contient actuellement qu'un commentaire. Le fichier rappelle que les vérifications de liens doivent aussi être retirées manuellement dans l'interface Netlify, si elles y sont installées.

## Points de vigilance

- Ne pas stocker les identifiants de base de données dans le dépôt.
- Vérifier les fonctions après chaque changement de schéma.
