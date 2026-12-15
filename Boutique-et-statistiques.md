# Boutique et statistiques

## Pages

- `shop.html` : page boutique du site.
- `stats.html` : tableau de bord de statistiques, protégé par un mot de passe.

## Fonctionnement de `stats.html`

- La page demande une connexion, puis appelle l'API `/api/stats` sur le site Netlify (30 jours par défaut).
- La réponse affiche les visiteurs, les pages vues, le ratio et les visiteurs en direct.
- Le mot de passe est la variable `STATS_PASSWORD`, à configurer dans Netlify. Ne jamais l'écrire dans le dépôt.

Les données proviennent de la table `pageViews` (voir [Base de données](Base-de-donnees)) et des fonctions `track` et `stats` (voir [Hébergement Netlify](Hebergement-Netlify)).

## Modifier une page

Relire les liens avec [Vérification des liens et des secrets](Verification-des-liens-et-secrets) avant de publier.
