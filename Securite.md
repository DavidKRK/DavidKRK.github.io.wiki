# Sécurité

## Contrôles automatiques

- **CodeQL** (`codeql.yml` et `security.yml`) : analyse statique.
- **Gitleaks** (`security.yml`) : détection de secrets. Sa configuration est dans `.gitleaks.toml`, qui n'exclut que des faux positifs de fichiers WordPress tiers.

## Audits de référence

Les audits du dossier `docs/` contiennent les constats détaillés. Celui du **8 décembre 2026** (`audit-securite-dependances-2026-12-08.md`) signale notamment :

- une politique CSP affaiblie par `unsafe-inline` ;
- un endpoint de rapport CSP non implémenté ;
- un épinglage incomplet des actions GitHub ;
- deux pipelines CodeQL en parallèle.

Ces constats doivent être vérifiés avant toute correction.

## Règles

- Ne jamais committer de secret. En cas de fuite, le révoquer avant tout autre geste.
- Les workflows qui touchent aux secrets doivent rester minimaux en permissions.
