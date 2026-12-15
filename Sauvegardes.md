# Sauvegardes

D'après le README, une archive complète du site est créée **chaque dimanche à 1 h UTC** et stockée dans les **GitHub Releases**. Les 8 dernières semaines sont conservées.

Le planning dimanche 01 h est défini dans `.github/workflows/maintenance.yml`.

## Restaurer une sauvegarde

1. Lister les releases : `gh release list --repo DavidKRK/DavidKRK.github.io`.
2. Télécharger l'archive voulue : `gh release download <tag> --repo DavidKRK/DavidKRK.github.io`.
3. Vérifier le contenu avant toute remise en ligne.

Ne pas écraser la branche `gh-pages` sans validation.
