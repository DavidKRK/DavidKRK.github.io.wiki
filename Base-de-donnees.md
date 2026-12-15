# Base de données

Les statistiques de visites sont stockées dans PostgreSQL, avec le schéma défini dans `db/schema.ts`.

## Schéma

- Table `pageViews` : enregistrements des visites, avec un index.

## Migrations

La configuration Drizzle (`drizzle.config.ts`) :

- dialecte : PostgreSQL ;
- schéma : `./db/schema.ts` ;
- sortie des migrations : `netlify/database/migrations`.

## Procédure

```bash
npx drizzle-kit generate
```

Relire le SQL généré avant toute application. Ne pas modifier une migration déjà appliquée.
