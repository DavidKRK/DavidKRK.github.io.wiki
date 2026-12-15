# Dépannage

## Un déploiement échoue

1. Consulter le run : `gh run list --workflow deploy.yml --limit 3`.
2. Lire les logs en échec : `gh run view <id> --log-failed`.
3. Relancer si l'échec est transitoire : `gh run rerun <id>`.

## Lighthouse échoue

Le score est sous le seuil (60 pour la performance, 85 pour les autres catégories). Voir [Performance et SEO](Performance-et-SEO).

## Une alerte de disponibilité

Le workflow `uptime.yml` vérifie le site toutes les 30 minutes et ouvre une issue en cas de panne. Vérifier d'abord le site dans un navigateur, puis le statut de GitHub Pages.

## Un lien est cassé

Le contrôle `link-check-pr.yml` s'appuie sur `.lychee.toml`. Certains domaines (réseaux sociaux, boutiques) sont exclus car ils bloquent les robots.

## Une synchronisation YouTube échoue

Voir [Synchronisation YouTube](Synchronisation-YouTube).
