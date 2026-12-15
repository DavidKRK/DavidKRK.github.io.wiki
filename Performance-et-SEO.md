# Performance et SEO

Le workflow `lighthouse.yml` mesure la performance, l'accessibilité, le SEO et les bonnes pratiques.

## Déclenchement

- sur chaque pull request ;
- chaque jour à 2 h UTC.

## Seuils

Le job échoue en dessous de **60** pour la performance et **85** pour les autres catégories (d'après le tableau du README).

Les rapports quotidiens peuvent créer une issue si les scores baissent.

## Audits existants

Trois audits datés sont dans le dossier `docs/` du dépôt :

- `audit-performance-accessibilite-2026-12-02.md`
- `audit-seo-mobile-2026-12-01.md`

## Améliorer un score

1. Relancer Lighthouse localement ou sur la PR.
2. Comparer au dernier rapport.
3. Corriger une catégorie à la fois, pour isoler la régression.
