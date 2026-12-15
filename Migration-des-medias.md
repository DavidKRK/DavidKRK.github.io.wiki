# Migration des médias

Le fichier `MEDIA_MIGRATION.md` décrit la migration des gros fichiers audio vers **Git LFS**.

## Objectifs

- Suivre les futurs fichiers audio avec Git LFS.
- Migrer les fichiers existants sans réécrire l'historique.

## Étapes non destructives

1. Installer Git LFS : `git lfs install`.
2. Vérifier que `.gitattributes` contient les motifs audio.
3. Lancer `scripts/migrate-to-lfs.sh`, qui convertit les fichiers du répertoire de travail.
4. Commiter et pousser.

Les anciennes versions restent dans l'historique.

## Purge de l'historique (destructif)

La purge avec `git filter-repo` ou BFG réécrit l'historique. Elle impose à tous les contributeurs de re-cloner le dépôt. À faire uniquement après coordination.
