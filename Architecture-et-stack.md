# Architecture et stack

Site officiel de David KRK, DJ et producteur. Site statique hébergé sur GitHub Pages.

## Stack

- HTML5, CSS3, JavaScript
- Service worker (PWA) : `sw.js`, `sw-register.js`
- Outils de build npm : csso, terser
- GitHub Actions pour le CI/CD, Lighthouse CI pour la performance
- Fonctions Netlify et base PostgreSQL (Drizzle) pour les statistiques : voir [Hébergement Netlify](Hebergement-Netlify) et [Base de données](Base-de-donnees)

## Branche de travail

La branche par défaut est **`gh-pages`**, pas `main`. Le déploiement se déclenche sur cette branche.

Pour les pages et le README, voir le [dépôt](https://github.com/DavidKRK/DavidKRK.github.io).
