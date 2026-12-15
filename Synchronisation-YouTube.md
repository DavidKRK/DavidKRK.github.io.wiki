# Synchronisation YouTube

Le workflow `youtube-sync.yml` s'exécute **chaque jour à 10 h UTC** et met à jour `music.html` avec les dernières vidéos de la chaîne YouTube.

## Points de vigilance

- L'heure est en UTC ; le README indique 10 h, à interpréter en UTC.
- Le workflow dépend de la clé API YouTube configurée dans les secrets du dépôt. Ne jamais l'afficher dans les journaux.
- Le backend synchronise aussi les vidéos dans sa propre base : voir [le wiki du backend](https://github.com/DavidKRK/davidkrk-automation-backend/wiki/Synchronisation-YouTube).

## En cas d'échec

Consulter le run : `gh run view <id> --repo DavidKRK/DavidKRK.github.io --log-failed`.
