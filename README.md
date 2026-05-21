# Vaaani AI

Multi-channel AI agent that runs the brand-deal pipeline for verified Instagram creators. India-first, English + Hindi.

> The canonical engineering spec is the [Vaaani Engineering Handover](docs/handover/README.md) (Sections 1–14). Read it end to end before opening a PR. Section 7 — compliance code patterns — is mandatory.

## Status

| Sprint | Weeks | Goal | State |
|--------|-------|------|-------|
| 0 | Pre-week-1 | External accounts + local toolchain | In progress |
| 1 | 1–2 | Foundation + scaffolding (deployable Next.js + auth + Postgres) | Pending |
| 2 | 3–4 | Media Kit V0.1 | Pending |
| 3 | 5–6 | Brand database + matcher | Pending |
| 4 | 7–8 | Outreach engine + rate limiter | Pending |
| 5 | 9–10 | Conversation state machine + pipeline | Pending |
| 6 | 11–12 | Calendar + co-pilot + approve-on-send | Pending |
| 7 | 13–14 | Contracts, escrow, reports, Demo Day polish | Pending |

## First-time setup

1. Work through [`SETUP.md`](SETUP.md) to provision external accounts and capture secrets into Doppler.
2. Install local toolchain (Node 22 LTS, pnpm 9, Docker Desktop, Doppler CLI, Vercel CLI, Fly.io CLI).
3. `pnpm install && pnpm db:push && pnpm dev` once the monorepo is scaffolded (Sprint 1).

## North Star

> We are protecting creator accounts above all else. When in doubt about whether something is compliant, do not ship it. Ask the founder. Slow is fine; banned creators is not.
