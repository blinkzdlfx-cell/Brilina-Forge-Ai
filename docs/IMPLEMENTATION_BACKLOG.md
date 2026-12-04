# Brilina Forge AI — Implementation Backlog

**Authority:** `docs/PRODUCT_MASTER_PLAN.md`  
**Audit baseline:** `main` at `021e21ee5209cebcfb5686c625072711235cad12`  
**Status:** Prioritized backlog; implementation has not started.

Priority meanings: **P0** blocks the agreed architecture or safe first release; **P1** required for a reliable product; **P2** later expansion.

## P0 — Close audit and establish target foundations

### M0.1 — Resolve live Supabase read access
- Repair the Supabase connector's read-only database connection.
- Read migration history, schemas, RLS policies, storage buckets and relevant Auth configuration.
- Compare live state with all 11 repository migrations.
- Do not apply, reset or alter migrations during this task.
- **Acceptance:** a documented live schema/migration inventory with discrepancies identified.

### M0.2 — Baseline runtime acceptance
- Establish the current Cloudflare Worker deployment, preview and custom-domain state.
- Test sign-in/session refresh, protected pages, chat stream first-byte behavior, stop/cancel, conversation load/save, file upload/download/delete, voice transcription and web search using an authorized test account.
- Record missing credentials or browser access as unknown.
- **Acceptance:** reproducible baseline checklist with actual evidence.

### M0.3 — Architecture and deployment documentation
- Publish the product master plan, repository audit, implementation backlog and deployment architecture.
- Replace Vercel-first operational instructions with the approved Cloudflare + Supabase target, while retaining a clearly labelled current-state record.
- Mark Netlify/Vercel instructions and Neon-based PR #1 as superseded; do not merge PR #1 unchanged.
- **Acceptance:** no document presents Vercel/Netlify/Neon as the approved target.

### M1 — Cloudflare application hosting
- Inspect Next.js 16.3.6, OpenNext 1.20.x, Wrangler 4.x and runtime-specific APIs.
- Build and preview the existing OpenNext Worker before considering any adapter change.
- Test SSR, route handlers that remain in the app, auth callback/session cookies, static assets, streaming, file references, environment bindings and error handling.
- Review Cloudflare's current adapter guidance; consider vinext only after a compatibility proof, not as an automatic migration.
- Remove Vercel as a required deployment target only after Cloudflare acceptance.
- **Acceptance:** clean build, local Worker preview, test deployment and authenticated smoke tests pass; rollback path recorded.

### M2 — Supabase Edge Functions backend foundation
- Create a minimal Edge Functions structure and shared request/auth/provider utilities.
- Define API contracts between Next.js UI and Edge Functions.
- Verify JWT validation, CORS, authorization, tenant isolation, timeouts, request size limits and secrets.
- Move backend responsibilities incrementally; do not duplicate business logic in both Next.js routes and Edge Functions.
- **Acceptance:** one vertical slice (authenticated request → Edge Function → Supabase/provider → response) works end-to-end before migrating all endpoints.

### M3 — Supabase data/auth/storage reconciliation
- Preserve the existing Supabase Auth, Postgres and private Storage design.
- Verify all current migrations and live state before proposing changes.
- Keep email/password, verification, password reset, sessions and RLS.
- Remove any unintended dependency on authenticator-app/TOTP MFA for ordinary sign-in; preserve owner-only AAL2 controls where already required.
- **Acceptance:** authenticated and cross-user isolation tests pass; no destructive migration or data reset.

## P1 — Complete the reliable assistant

### M4 — Provider adapters and model registry
- Preserve existing Cloudflare and Gemini paths; audit Groq's actual conversational versus vision use.
- Implement a centralized capability registry with text, vision, tools, structured output, streaming, embeddings, transcription and other specialized capabilities as needed.
- Keep internal-only models out of the user selector unless also approved for chat.
- Add adapter contract tests, timeout handling, quota/error normalization and safe fallback rules.
- Keep provider keys server-side and customer-owned.
- **Acceptance:** every selectable model passes text-chat contract tests; unsupported capability requests fail safely.

### M5 — Chat reliability and UI acceptance
- Preserve existing chat/sidebar/composer components.
- Verify persistent history, message ordering/idempotency, edit/regenerate, stop, retry, error states, reconnection and restored scroll behavior.
- Keep native streaming; do not buffer the whole answer to simulate streaming.
- Use Realtime only for persisted state synchronization where it adds value.
- **Acceptance:** authenticated preview workflow passes on desktop and mobile.

### M6 — Search, image and document workflows
- Preserve Tavily and current bounded search safeguards.
- Verify image/document ownership before provider processing.
- Add provider capability checks and bounded extraction, file sizes, timeouts and partial failure reporting.
- Keep private files in Supabase Storage.
- **Acceptance:** real test files pass through upload → validation → processing → response without exposing private URLs or secrets.

### M7 — Durable background execution
- Remove Netlify dispatch and Netlify-specific environment variables after the replacement is verified.
- Select a durable execution design based on current Supabase Edge Function limits and supported scheduling/queue primitives.
- Persist jobs, idempotency, attempts, checkpoints, outputs and events in Supabase.
- Use bounded jobs that can resume; do not run an unbounded 9-minute request inside a single function.
- **Acceptance:** interruption, duplicate dispatch, retry, cancellation and recovery tests pass.

### M8 — Intelligent orchestration and recursive verification
- Build Request Analyzer, Planner, Scheduler, Execution Manager, Verification Manager and State Manager as modules first.
- Validate model-generated task DAGs, dependencies, permissions, budgets and acceptance criteria.
- Run independent tasks within controlled concurrency; execute dependencies in order.
- Verify every task; recursively split oversized verification; reject parents until required children pass.
- Re-run checks after correction and invalidate stale verification after output changes.
- Persist task states, evidence, events and checkpoints.
- **Acceptance:** tests cover simple direct requests, multi-task DAGs, parallel work, dependency ordering, nested verification, failure/correction, budget exhaustion and recovery.

### M9 — Security, quotas and production hardening
- Test RLS and user/tenant isolation across conversations, files, jobs and Realtime.
- Add per-user/provider quotas, rate limits, concurrency and output caps.
- Validate prompt-injection boundaries and treat tool/provider output as untrusted.
- Add redacted logs, monitoring, backups, data export/deletion and cleanup.
- Tighten GitHub Actions permissions and use frozen lockfile installs; avoid automatic writes to main.
- **Acceptance:** security and failure matrix passes; recovery and backup procedures are documented.

## P2 — Distribution and developer workspace

### M10 — BYOK/self-hosting release
- Remove hardcoded project-specific public configuration from the reusable deployment path.
- Provide customer-specific environment templates, migrations, setup checks, Cloudflare deployment steps and Supabase configuration.
- Document provider keys, quotas, upgrades, backups, troubleshooting and data portability.
- Audit all dependency/model/asset licenses and replace or correct the repository LICENSE notice after ownership review.
- **Acceptance:** a clean test customer can deploy using only their own accounts and credentials.

### M11 — Full GitHub developer workspace
- Preserve the existing bounded GitHub coding agent.
- Add repository overview, file search, codebase summaries, diff/review UI and test execution in a sandbox.
- Require user approval for writes, commits, PRs and deployments.
- Use least-privilege GitHub permissions and auditable actions.
- **Acceptance:** read-only inspection works by default; mutations are approved and isolated.

## Cross-cutting rules

- Work on a feature branch and open a reviewable PR; do not commit implementation directly to `main`.
- Re-read current HEAD before each batch.
- Do not introduce a new database, cache, queue, microservice or workflow framework without a measured requirement.
- Do not deploy to production, change DNS/secrets, provision paid infrastructure or apply live migrations without separate explicit approval.
- Every milestone records changed files, commit SHA, tests, CI, preview/live tests, rollback and remaining unknowns.
- Keep source, automated test, preview, provider and live acceptance evidence distinct.
