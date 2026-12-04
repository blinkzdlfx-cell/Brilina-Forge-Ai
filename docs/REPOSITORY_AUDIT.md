# Brilina Forge AI — Milestone 0 Repository Audit

**Audit date:** 2026-12-04  
**Repository:** `blinkzdlfx-cell/Brilina-Forge-Ai`  
**Branch reviewed:** `main`  
**Baseline commit:** `021e21ee5209cebcfb5686c625072711235cad12`  
**Scope:** GitHub source, configuration, tests, CI metadata, documentation and read-only Supabase project metadata.  
**Changes made to application/runtime/database:** None during the audit.

## 1. Executive summary

Brilina Forge AI is an existing Next.js 16 / React 19 application with a substantial chat interface, Supabase Auth and persistence, private file workflows, AI SDK streaming, web search, voice transcription, background-job records and a bounded GitHub coding agent.

The current implementation is not aligned with the approved target architecture. Its documentation and background-job execution still describe Vercel plus Netlify, while the approved target is Cloudflare application hosting and Supabase Edge Functions for backend responsibilities.

The most significant confirmed gap is that the repository has no `supabase/functions/` directory and the connected Supabase project reports no deployed Edge Functions. Existing background jobs are dispatched to a Netlify Background Function. A migration to Supabase Edge Functions and a durable execution design is therefore required.

The source-level audit is complete. Runtime acceptance is not complete: the live Supabase database read operations failed due a connection authentication error, and no live Cloudflare deployment or authenticated browser/provider tests were run.

## 2. Repository and CI evidence

- Repository is public; default branch is `main`.
- Audited tree contains 284 tracked paths.
- Baseline commit: `021e21ee5209cebcfb5686c625072711235cad12`, dated 2026-10-29.
- Main branch protection is disabled.
- One open pull request exists: PR #1, `docs: define Brilina Forge workspace roadmap`. It proposes a Neon-based workspace and must not be merged unchanged because the approved architecture retains Supabase.
- Latest GitHub Actions run for the baseline commit: CI run #40952300874, completed successfully on 2026-10-29.
- The actual CI workflow runs tests, lint, TypeScript checking, native Next.js build and OpenNext Cloudflare Worker build. It does not run the Docker build described by some older documentation.
- CI grants `contents: write` and includes a step that can commit a refreshed pnpm lockfile directly to `main`. This should be reviewed for least privilege and reproducible builds.
- Package scripts include `build`, `build:worker`, `preview` and `deploy`. The package uses Next.js 16.3.6, React 19.3.0, AI SDK 7 and OpenNext Cloudflare 1.20.x. Node.js >=22 and pnpm 10 are documented.

## 3. Evidence matrix

| Area | Repository evidence | Status |
|---|---|---|
| Chat UI | Responsive chat, sidebar, composer, model selector, message actions, Markdown/code rendering and activity UI | **Implemented in source**; browser acceptance unknown |
| Auth | Supabase SSR client, fresh `auth.getUser()`, `user_access` fail-closed checks, owner metadata and AAL2 admin guard | **Implemented in source**; live auth/RLS acceptance unknown |
| Conversations | APIs for conversations, messages, versions, branching, title and lifecycle | **Implemented in source**; live persistence acceptance unknown |
| File storage | Direct upload intent/completion, private storage metadata and file ownership routes | **Implemented in source**; live bucket/policy acceptance unknown |
| Voice | Server-created session, 10-minute cap, bounded retry and private audio file reference; transcription calls Cloudflare Workers AI HTTP API | **Implemented in source**; live provider acceptance unknown |
| Chat streaming | AI SDK `streamText`, native UI message stream, stop/cancel and optional resumable stream path | **Implemented in source**; Cloudflare runtime behavior unknown |
| Web search | Tavily tool and bounded result handling in `lib/tavily-search.mjs` | **Implemented in source**; live provider behavior unknown |
| Model registry | Central file with Cloudflare, Gemini and Groq model definitions; current capabilities are mainly text/vision | **Partial** against target capability registry |
| Provider adapters | Cloudflare and Gemini conversational model paths; Groq currently documented/used for vision | **Partial** against target provider coverage |
| Background jobs | Postgres job/event tables, status endpoints and polling UI; Netlify function executes work | **Partial**; wrong execution platform for target |
| Supabase Edge Functions | No `supabase/functions/` source directory; connected project returns an empty function list | **Missing** |
| Orchestration | Bounded tool steps and GitHub agent limits exist; no verified planner/task DAG/recursive verification system | **Missing/partial** |
| GitHub coding agent | OAuth/PAT, repo allowlist, bounded tools, branch/commit/PR/CI operations | **Implemented foundation**; complete workspace/diff/sandbox workflow remains partial |
| Self-hosting/BYOK | Environment template exists, but Wrangler config hardcodes one Supabase URL and publishable key; README describes owner-specific deployment | **Partial** |
| Licensing | Repository LICENSE is MIT and lists shadcn as copyright holder | **Requires ownership and distribution review before commercial sale** |

## 4. Confirmed configuration and documentation inconsistencies

1. **Hosting conflict:** README and controlling `NEXT_PHASE_PLAN.md` describe Vercel as primary; OpenNext/Wrangler scripts and config are present but documented as fallback.
2. **Multiple platforms:** `vercel.json`, `netlify.toml`, and `netlify/functions/process-forge-job.mts` coexist with Cloudflare configuration.
3. **Background execution:** `app/api/jobs/route.ts` requires `NETLIFY_BACKGROUND_FUNCTION_URL` and `NETLIFY_WORKER_SECRET`; the worker is in Netlify. The background-job contract test explicitly asserts this.
4. **No Supabase Functions:** No source or deployed Edge Functions were found.
5. **Wrangler portability:** `wrangler.jsonc` embeds a specific Supabase project URL and publishable key, plus a Cloudflare account ID. These values are not service secrets, but make the checked-in deployment configuration customer-specific.
6. **CI mismatch:** the workflow has no Docker build step, despite documentation claiming one. It has broad write permission and an automatic lockfile commit to `main`.
7. **Voice documentation:** source and migration use a 10-minute recording limit and private audio bucket. Some older documentation says 15 minutes or claims durable audio storage is not implemented.
8. **Migration documentation:** 11 SQL migration files exist. Older schema docs describe only the initial empty-project setup. The GitHub plugin migration is marked as requiring separate approval before application.
9. **Open PR #1:** its proposed Neon architecture conflicts with the approved Supabase architecture.
10. **License:** the current MIT license's copyright notice needs review against actual project ownership and the planned commercial BYOK distribution model.

## 5. Supabase project checks

The repository configuration identifies project `jjocynbtuafdokkjemym`. The connected Supabase account lists it as `ACTIVE_HEALTHY` in region `eu-west-3`, PostgreSQL 17.11.

The live Edge Function listing returned an empty list.

The live migration-history and table-inspection calls did not complete: the Supabase connector returned PostgreSQL authentication failures for its read-only database user. Consequently:
- The 11 migration files in Git are confirmed.
- Their application state in the live project is **unknown**.
- Live RLS, table definitions, storage buckets and policies are **unknown**.
- No live database change was attempted.

Do not infer applied migrations from filenames or older documentation. Resolve the read-only database connection before any schema-dependent implementation or migration.

## 6. Runtime and deployment verification limits

The latest GitHub Actions CI run passed. The workflow source confirms tests, lint, typecheck, native Next.js build and OpenNext Worker build were included.

Not independently verified in this audit:
- Cloudflare Worker deployment and production URL health.
- Current custom domain/DNS and deployment routing.
- Live authenticated chat, stream cancellation and recovery.
- Live Supabase Auth, RLS and storage policies.
- Cloudflare Workers AI, Gemini, Groq and Tavily credentials/quota.
- Background job execution in a live environment.
- Customer-style clean BYOK deployment.

A green CI run is not a substitute for these checks.

## 7. Security, reliability and maintainability observations

- The source uses a server-only Supabase service-role client; protected routes use a verified user context and fail closed when the access row is unavailable.
- GitHub connection tokens are stored encrypted in Supabase and repo access is allowlisted; keep these controls and add review/approval gates for consequential actions.
- Background job state is persisted, but execution currently relies on a Netlify secret and external Netlify URL.
- The chat route has request/context/image limits and tool-step bounds.
- CI's write permissions and direct lockfile commit to main are unnecessary for ordinary verification and should be tightened in a later implementation change.
- The model registry has only `text` and `vision` capability types; it does not yet express all capabilities required by the master plan.
- The current codebase should be preserved. Do not rebuild the UI, Auth, conversation persistence or GitHub agent without a demonstrated defect.

## 8. Milestone 0 outcome

**Source/configuration review:** complete.  
**Formal backlog:** prepared in `docs/IMPLEMENTATION_BACKLOG.md`.  
**Target architecture:** documented in `docs/DEPLOYMENT_ARCHITECTURE.md` and `docs/PRODUCT_MASTER_PLAN.md`.  
**Live runtime/database acceptance:** blocked by unavailable read-only database access and lack of live browser/provider verification.

No application code, production deployment, DNS, secrets, or database migrations were changed.
