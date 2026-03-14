# Projects — Vedran Pranjic

_Last updated: 2026-03-14_

## Active Builds

### Avano

Insurance brokerage startup. Courtage-based, targeting SMEs and startups.

- Acquiring InSalvo Consulting GmbH (shell) — rename to Avano GmbH
- Sister Melanie = Geschäftsführerin + partner
- FINMA VBV registration pending (3–4 months)
- Sales team transferring from Z-Elite (4 agents, all FINMA-certified)
- Stack: TBD — nothing built yet
- Status: Entity acquisition phase

### Insure Switzerland

B2C web product for expats in Switzerland. Insurance education + dynamic risk analysis + broker referral.

- MVP live: https://insure-switzerland.vercel.app
- Stack: Next.js 15, Vercel
- Status: Live, Phase 2 TBD after user testing

### Gruber Service-Rapport

Field service rapport app for Gruber Pumpen (client project).

- Live: https://gruber-service-rapport.vercel.app
- Stack: Next.js 14, Supabase, Zoho Books EU, Resend, Vercel
- Path: `projects/gruber-service-rapport/`
- Phase 2 open: push PDF to Zoho (needs OAuth re-auth), verify gruber-pumpen.ch DNS in Resend, re-enable admin auth before go-live

## Stack Defaults

- Frontend: Next.js 14+ (App Router), TypeScript, Tailwind CSS
- DB: Supabase (Postgres + RLS)
- Deploy: Vercel
- Email: Resend
- Auth: Supabase Auth (never roll custom crypto)
- MCP: Context7 always active

## Conventions

- Version all output files: `-v1`, `-v2`, `-v3` suffix — never overwrite
- Tom review required before any significant production deploy
- No mock data in production builds
