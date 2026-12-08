# Soirée GEA vs IFSI — Vitrine & Caisse

- `/` : écran vitrine (score en direct) — `/#caisse` : la caisse
- `api/state.js` : API (GET score, POST add / undo / reset), données dans **Supabase (Postgres)**
- `supabase/schema.sql` : table `events` à créer une fois dans le SQL Editor de Supabase

## Variables d'environnement (Vercel)
- `SUPABASE_URL` et `SUPABASE_SERVICE_ROLE_KEY` : ajoutées automatiquement par l'intégration Supabase de Vercel
- `CODE_HASH` (optionnel) : SHA-256 du code d'accès, sinon le hash par défaut du projet

## Données
Aucune ligne n'est supprimée : « Annuler » -> `undone`, « Remise à zéro » -> `archived`.
La table a le RLS activé sans policy : seule l'API (clé service_role, côté serveur) y accède.
