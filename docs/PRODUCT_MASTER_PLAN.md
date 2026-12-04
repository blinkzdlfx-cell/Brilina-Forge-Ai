# Brilina Forge AI — Product Master Plan

**Product:** Brilina Forge AI  
**Brand:** Brilina Dev  
**Repository:** `blinkzdlfx-cell/Brilina-Forge-Ai`  
**Planning horizon:** 2027  
**Status:** Approved product direction; repository audit completed at source level; runtime migration and implementation verification pending.

## 1. Product vision

Build a reliable, general-purpose AI assistant first, then expand it into a capable coding assistant that can understand repositories and support real development work.

The product must not be a thin wrapper around one model. It should provide a stable user experience, secure provider integrations, persistent context, bounded tool execution, recoverable background work, and verifiable results.

## 2. Distribution and ownership model

Brilina Forge AI is intended to be distributed as self-hostable software using a bring-your-own-keys (BYOK) model.

Each customer should deploy and operate their own:
- Cloudflare account and application deployment.
- Supabase project, database, authentication and storage.
- AI provider accounts and API keys.
- Domain, email delivery and other optional integrations.

Customer requests must not consume Brilina's personal provider quotas or infrastructure by default. Secrets stay within each customer's server-side environment. Setup, migrations, backup, upgrade, troubleshooting and provider configuration must be documented.

Before commercial distribution, review dependency, model, UI asset and repository licenses; establish the product's own copyright and license terms. The current repository LICENSE is MIT and names shadcn as copyright holder; this must be resolved before sale or relicensing.

## 3. Target architecture

### Application delivery
- **Cloudflare Workers:** host and deliver the Next.js application, SSR/runtime where required, static assets, routing, CDN and custom-domain HTTPS.
- Reuse the existing OpenNext configuration initially if it passes the compatibility and live-preview gates. Do not migrate to another adapter solely because it is newer.
- Keep the UI and server/backend boundaries explicit.

### Backend
- **Supabase Edge Functions:** backend API entry points, server-side authorization, AI provider orchestration, capability-aware model routing, tool coordination, bounded execution, usage accounting and job dispatch.
- Move responsibilities from existing Next.js API routes incrementally. Do not duplicate two competing backend implementations.
- Long-running tasks must use bounded jobs, persisted state and resumable execution. An Edge Function must not be treated as an unlimited worker.

### Data and identity
- **Supabase PostgreSQL:** profiles, preferences, conversations, messages, model/provider configuration, usage, task graphs, task states, events, checkpoints and verification results.
- **Supabase Auth:** identity, login, email verification, password recovery, session management and authorization. For the initial invite-only product, public sign-up remains disabled and the owner provisions accounts. Ordinary user sign-in must not require authenticator-app/TOTP MFA; preserve stronger AAL2 checks for owner/admin operations where configured.
- **Supabase Storage:** private user-owned files and generated artifacts, with short-lived access and ownership validation.
- Enforce RLS and server-side authorization. Never expose service-role keys or provider secrets.

### Providers
Initial provider integrations to support:
- Cloudflare Workers AI.
- Google Gemini through Google AI Studio API.
- Groq.
- Hugging Face may be evaluated later; do not assume a permanent free inference allowance.

Provider/model availability, pricing, terms, quotas and capabilities must be checked at implementation time. Do not hardcode assumptions about free access.

## 4. Model registry and routing

Maintain a centralized provider-independent registry. Each model definition should declare:
- Provider and provider model identifier.
- Supported capabilities: conversational text, vision, tool calling, structured output, streaming, embeddings, transcription, speech, image generation or other specialized tasks.
- Context/output limits when verified.
- Availability and configuration requirements.
- Whether it is selectable by the user or reserved for internal use.

The chat model selector must contain only models approved for conversational text generation. Specialized models remain hidden unless they also support text chat and are explicitly approved for selection. A model supporting both text and vision may serve both roles.

Never silently switch the user's selected model. Fallback is allowed only between compatible conversational models under explicit rules. Reject unsupported capabilities safely.

## 5. General assistant experience

The first stable release should include:
- Responsive desktop and mobile chat.
- New chat, conversation history, rename, search, archive and delete.
- Persistent conversations and messages.
- Follow-up context, edit and regenerate.
- Copy text/code, stop/cancel, retry and clear error states.
- Streaming responses, Markdown, tables and readable code blocks.
- User preferences, theme settings and model selection.
- Image and document understanding when the chosen model/provider supports it.
- Web search when configured, with source provenance and clear failure behavior.

Keep ordinary questions simple. Do not invoke elaborate planning for a short answer or routine chat.

## 6. Intelligent orchestration

Use AI intelligence together with deterministic application control. The model may propose a plan, task graph and acceptance criteria; trusted application code validates and schedules the work.

Logical components (initially modules, not separate microservices):
1. Request Analyzer.
2. AI Planner.
3. Task Scheduler.
4. Execution Manager.
5. Verification Manager.
6. State Manager.

The system should:
- Choose direct response for simple requests.
- Decompose complex requests when task size, dependencies, provider limits or reliability justify it.
- Represent dependencies as a validated directed acyclic graph.
- Run independent tasks concurrently only within configured limits.
- Execute dependent tasks in order.
- Persist state, results, events and checkpoints.
- Resume safely after transient failure.
- Limit task count, depth, retries, duration, concurrency and resource use.
- Avoid duplicate side effects with idempotency and explicit approvals.

Do not expose private model chain-of-thought. Show only truthful user-facing activity derived from actual execution events.

## 7. Recursive verification

Verification is a core product requirement, not an optional final review.

- Every decomposed task receives its own acceptance criteria and verification plan.
- A task is not accepted merely because the model generated output.
- If a verification is too large, it may be decomposed into smaller verification tasks.
- Independent checks can run concurrently; dependent checks must respect dependencies.
- A parent task is accepted only when its required child tasks and checks pass.
- Failures must retain evidence and reason; correction tasks may be created and affected checks rerun.
- Any output change invalidates stale verification results.
- Integration and final delivery have their own acceptance checks.
- Bound recursive verification depth, task count, retries and budget.

Distinguish planned, generated, verified and accepted states.

## 8. Durable task state and activity

Persist task graphs, task states, events, checkpoints, outputs and verification results in PostgreSQL. Use a durable execution mechanism compatible with the chosen platform's current limits.

User-facing activity must reflect actual events such as queued, started, tool called, checkpoint saved, verification started/completed, retrying, blocked, failed, cancelled and delivered. Do not invent percentages or claim that a tool/test ran when it did not.

Use HTTP streaming/SSE for ordinary response delivery. Use Supabase Realtime for persisted state synchronization, task status and notifications when useful. WebSockets are not a default requirement; introduce them only for a demonstrated bidirectional use case. The model must not choose the transport protocol.

## 9. Security and reliability

- Server-side secrets only; least-privilege credentials.
- Supabase RLS and explicit user/tenant isolation.
- Validate inputs, model-generated plans and tool outputs.
- Treat retrieved web pages, files and tool results as untrusted data.
- Rate limits, quotas, concurrency caps and bounded outputs.
- Explicit approval for consequential actions such as repository writes, commits, PRs and deployments.
- Do not execute untrusted generated code without an appropriate sandbox.
- Safe retries, idempotency, cancellation, checkpoints and cleanup.
- Redacted diagnostics; never log secrets or private content.
- Data export, deletion, retention and backup procedures.

## 10. GitHub coding workspace

The repository already contains a bounded GitHub coding agent. Preserve and audit it; do not rebuild it.

The later full coding workspace should add or strengthen:
- GitHub authorization and explicit repository selection.
- Read-only repository inspection by default.
- Codebase summaries, file search and architecture understanding.
- Proposed code changes and readable diffs.
- Test execution in an isolated environment.
- User review and approval before writes, commits, PRs or deployment.
- Auditable actions and least-privilege scopes.

## 11. Implementation sequence

1. Complete repository audit, evidence matrix, architecture decisions and backlog.
2. Establish Cloudflare application hosting using the existing OpenNext path if compatible.
3. Establish Supabase Edge Functions backend foundation and secure request/auth boundaries.
4. Reconcile Supabase Auth, PostgreSQL, Storage and current migrations; verify data isolation.
5. Migrate AI provider adapters and the model registry; establish secure BYOK configuration.
6. Stabilize chat, streaming, cancellation, persistence, retry, context and user interface.
7. Add image/document/search capabilities with verified provider contracts.
8. Replace Netlify background dispatch with bounded, durable Supabase-based task execution.
9. Build orchestration, task graphs, recursive verification, checkpoints and truthful activity.
10. Harden security, quotas, observability, backup, recovery and self-hosting.
11. Expand the existing GitHub coding agent into the complete developer workspace.
12. Prepare commercial distribution, licensing, upgrade and customer deployment documentation.

Each milestone has its own acceptance gate. No production deployment, live migration, DNS change, secret change, paid service provisioning or destructive action without separate explicit approval.

## 12. Development rules

- Preserve existing working code and UI.
- Inspect current source before every implementation batch.
- Write or update specifications before implementation.
- Make changes in reviewable branches, not directly on `main`.
- Do not add databases, queues, caches, microservices or frameworks without measured need.
- Run focused tests and full relevant CI before advancing.
- A passing build is not proof of live behavior.
- Report source evidence, automated tests, preview tests, live provider tests and unknowns separately.
- Keep this document and the implementation backlog synchronized with approved decisions.
