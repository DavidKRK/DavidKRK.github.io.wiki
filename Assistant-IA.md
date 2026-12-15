# Assistant IA

Le dépôt utilise Gemini CLI dans des workflows GitHub Actions. Les consignes sont dans `GEMINI.md`.

## Workflows concernés

- `gemini-cli.yml`
- `gemini-pr-review.yml`
- `gemini-issue-automated-triage.yml`
- `gemini-issue-scheduled-triage.yml`

## Règles (extraits de GEMINI.md)

- Partir des logs de l'échec et du workflow qui l'a déclenché, puis expliquer la cause avant de proposer une correction.
- Préférer la plus petite modification de workflow qui résout le problème.
- Valider les changements du pipeline Node avec `npm ci` et `npm run build`.
- Modèle par défaut : `gemini-2.5-flash`. Un modèle non supporté revient à ce modèle, avec une explication dans les logs.
- Hors d'une PR, ne pas supposer qu'une nouvelle branche pourra être poussée : signaler le blocage.

La branche par défaut est `gh-pages`.
