# Conventions

## Code

- TypeScript everywhere — no untyped JS in production
- Tailwind for styling — no CSS modules, no styled-components
- App Router only — no Pages Router
- Environment variables for all secrets — never hardcode
- Supabase RLS enabled by default — never expose data without row-level policies
- Error boundaries on all async operations
- Loading states on all user-facing fetches

## Git

- Commit messages: imperative mood ("Add PDF upload", not "Added PDF upload")
- One logical change per commit
- No commented-out code in commits

## Output Files

- Always version: `filename-v1.pdf`, `filename-v2.pdf` — never overwrite previous versions
- PDFs and exports go in `exports/` subdirectory

## Naming

- Files: kebab-case
- Components: PascalCase
- Hooks: camelCase with `use` prefix
- API routes: kebab-case

## Review Gate

Significant production changes require Tom review before deploy:

- New or changed API routes
- Auth or RLS changes
- DB schema changes
- Storage or email integrations
- New third-party integrations

Minor changes (copy, config, hotfixes) can ship without review.
