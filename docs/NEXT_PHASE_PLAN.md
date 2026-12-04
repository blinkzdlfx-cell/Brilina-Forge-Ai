# Brilina Forge AI — Implementation Roadmap

**Architecture authority:** [Product Master Plan](PRODUCT_MASTER_PLAN.md)  
**Deployment authority:** [Deployment Architecture](DEPLOYMENT_ARCHITECTURE.md)  
**Audit baseline:** `main` at `021e21ee5209cebcfb5686c625072711235cad12`  
**Current status:** Source/configuration audit completed; live database and runtime acceptance remain open.

This document is a concise execution index. The detailed requirements are in the product master plan; prioritized work and acceptance criteria are in [IMPLEMENTATION_BACKLOG.md](IMPLEMENTATION_BACKLOG.md). The previous Vercel-first roadmap is superseded and must not be used as the target architecture.

## Milestone 0 — Repository and environment audit

**Source/configuration review: complete.**  
**Live acceptance: still open.**

Completed:
- Inspected the repository tree, package scripts, runtime configuration, API routes, provider registry, migrations, tests, CI workflow, deployment docs and open PRs.
- Identified current Netlify background dispatch, absent Supabase Edge Functions, hardcoded project-specific public config, CI permission issues and stale architecture documents.
- Added the formal repository audit, product master plan, deployment architecture and implementation backlog.

Outstanding:
- Restore read-only access to the live Supabase migration history, schema, RLS and storage policies.
- Verify the current Cloudflare deployment and authenticated application workflows.
- Record actual live provider and browser acceptance evidence.

Do not begin production migrations or deployment changes while these gates remain unknown.

## Milestone 1 — Cloudflare application hosting

Use the existing OpenNext/Wrangler path as the first candidate. Verify Next.js 16 compatibility, build, preview, SSR, auth/session cookies, static assets, streaming, API routing and custom-domain behavior. Evaluate vinext only if the existing path has a demonstrated blocker and a compatibility proof.

## Milestone 2 — Supabase Edge Functions backend

Establish shared request, JWT validation, authorization, CORS, error, logging and provider utilities. Migrate one backend vertical slice first. Avoid parallel duplicate business logic in Next.js route handlers and Edge Functions.

## Milestone 3 — Supabase Auth, PostgreSQL and Storage reconciliation

Verify all existing migrations and live state read-only. Preserve existing data, RLS, user isolation, Auth sessions, conversation/message persistence and private storage. Propose schema changes only after reconciling repository and live state.

## Milestone 4 — Provider adapters and model registry

Preserve existing Cloudflare and Gemini paths; audit Groq usage. Expand capability metadata, separate conversational models from specialized models, normalize provider errors and enforce safe model selection/fallback rules.

## Milestone 5 — Chat engine and UI acceptance

Verify streaming, persistence, context, stop/cancel, retry, edit/regenerate, message ordering, restored history, mobile/desktop behavior and user-visible errors. Preserve existing UI and native streaming.

## Milestone 6 — Search, image and document workflows

Preserve Tavily safeguards. Verify private-file ownership, provider capability routing, image/document extraction, size limits, timeouts and partial failures.

## Milestone 7 — Durable background execution

Replace Netlify dispatch with a bounded Supabase-based execution design. Verify current Edge Function limits and durable scheduling/queue capabilities before choosing the mechanism. Persist jobs, idempotency, attempts, checkpoints, outputs and events.

## Milestone 8 — Orchestration and recursive verification

Build the planner, DAG validation, scheduler, execution manager, verification manager and state manager as modules first. Every task must have acceptance criteria and verification. Support recursive verification with bounded depth, retries and budgets; a parent is not accepted until required child checks pass.

## Milestone 9 — Security, reliability and self-hosting

Verify RLS and tenant isolation, quotas, rate limits, provider secret handling, prompt-injection boundaries, redacted diagnostics, backups, recovery, export/deletion and customer BYOK deployment. Review product/dependency/model licenses before commercial distribution.

## Milestone 10 — Full GitHub developer workspace

Preserve the existing bounded GitHub coding agent. Add or strengthen diff/review UX, isolated test execution, approvals for repository mutations and auditable actions.

## Execution rules

- Work on review branches; do not implement directly on `main`.
- Re-read current HEAD before every milestone.
- Preserve working code and avoid unnecessary rewrites.
- Do not provision paid infrastructure, change DNS/secrets, deploy production or apply live migrations without separate explicit approval.
- Record source evidence, automated tests, preview tests, live provider tests and unknowns separately.
- A successful build or CI run is not proof of production behavior.
