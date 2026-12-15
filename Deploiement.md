# Déploiement

Le site est déployé sur GitHub Pages par le workflow `.github/workflows/deploy.yml`.

## Déclenchement

- à chaque push sur la branche `gh-pages` ;
- sur demande manuelle (`workflow_dispatch`).

## Étapes

1. Installation de Node 22.
2. Préparation du site, puis `configure-pages`.
3. Envoi de l'artefact (`upload-pages-artifact`).
4. Publication (`deploy-pages`) dans l'environnement `github-pages`.

Le domaine est défini dans le fichier `CNAME` (www.davidkrk.com d'après le README).

## Vérifier un déploiement

```bash
gh run list --repo DavidKRK/DavidKRK.github.io --workflow deploy.yml --limit 3
```
