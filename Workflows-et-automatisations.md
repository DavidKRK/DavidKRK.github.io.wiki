# Workflows et automatisations

Le dossier `.github/workflows/` contient 16 workflows. Les horaires sont en UTC.

## Automatisations principales (d'après le README)

| Automatisation | Fréquence | Workflow |
|----------------|-----------|----------|
| Audits de performance (Lighthouse) | quotidienne, 2 h | `lighthouse.yml` |
| Synchronisation YouTube | quotidienne, 10 h | `youtube-sync.yml` |
| Surveillance de disponibilité | toutes les 30 min | `uptime.yml` |
| Déploiement du site | à chaque push sur `gh-pages` | `deploy.yml` |
| Analyse de sécurité (CodeQL, Gitleaks) | PR, push, lundi | `security.yml` |
| Compression des images | à l'ajout d'images | `images.yml` |
| Détection de nouvelle musique | modification de `music.html` | `music-social.yml` |
| Maintenance | dimanche 01 h, lundi 08 h | `maintenance.yml` |

## Autres workflows

- `build-check.yml`, `codeql.yml`, `link-check-pr.yml`, `release.yml`
- `gemini-cli.yml`, `gemini-pr-review.yml`, `gemini-issue-automated-triage.yml`, `gemini-issue-scheduled-triage.yml` : voir [Assistant IA](Assistant-IA)

Avant de modifier un workflow, lire son fichier et son dernier run : `gh run list --workflow <nom>`.
