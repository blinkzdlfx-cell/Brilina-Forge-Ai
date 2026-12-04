# Brilina Forge AI

Brilina Forge AI is a Next.js 16 / React 19 AI assistant by Brilina Dev. The repository already contains a responsive chat application, Supabase Auth and persistence integrations, AI SDK streaming, private file workflows, web search, voice transcription and a bounded GitHub coding agent.

**Important:** The current source and the approved target architecture are not yet the same. This repository currently documents Vercel as the primary application runtime and uses a Netlify Background Function for long-running jobs. The approved target is Cloudflare application hosting with Supabase Edge Functions as the backend. The migration has not yet been implemented or runtime-verified.

## Product and architecture documentation

- [Product master plan](docs/PRODUCT_MASTER_PLAN.md) — approved product vision, target architecture, BYOK model, orchestration and verification requirements.
- [Deployment architecture](docs/DEPLOYMENT_ARCHITECTURE.md) — current-to-target platform responsibilities and migration gates.
- [Repository audit](docs/REPOSITORY_AUDIT.md) — evidence-based source/configuration review.
- [Implementation backlog](docs/IMPLEMENTATION_BACKLOG.md) — prioritized milestones and acceptance criteria.
- [Implementation specification](docs/IMPLEMENTATION_SPEC.md) — detailed historical and product requirements; defer to the master plan when they conflict.
- [GitHub agent setup and safety](docs/GITHUB_AGENT.md).

## Current source capabilities

- **Chat:** responsive UI, conversation sidebar, model selector, message actions, Markdown and code rendering, AI SDK streaming and cancellation.
- **Persistence and identity:** Supabase SSR Auth, user access checks, conversation/message APIs and private file metadata/storage flows.
- **Models:** Cloudflare Workers AI and Gemini conversational model paths; Cloudflare and Groq vision-capable model paths. The current registry primarily models `text` and `vision` capabilities and needs expansion.
- **Search:** Tavily integration with bounded results, response size, retries and source URL validation.
- **Voice:** authenticated recording sessions, a server-enforced 10-minute maximum and private audio file references; transcription uses Cloudflare Workers AI over HTTPS.
- **GitHub:** a bounded coding agent with repository allowlists and controlled branch/commit/PR/CI operations. This is a foundation, not yet the complete developer workspace.
- **Background jobs:** durable job/event records and a status UI exist, but the current worker dispatch is Netlify-specific. It is not yet the approved Supabase Edge Functions execution design.

Source presence does not prove live provider, deployment or browser acceptance. See the audit report for what remains unknown.

## Approved target deployment

| Platform | Target role |
|---|---|
| Cloudflare Workers | Next.js application hosting/runtime, static assets, routing, CDN and custom domain |
| Supabase Edge Functions | Backend APIs, authorization, AI orchestration, provider adapters and bounded job execution |
| Supabase PostgreSQL | Conversations, messages, profiles, usage, task state, events and checkpoints |
| Supabase Auth | Identity, sessions, verification, recovery and authorization |
| Supabase Storage | Private user-owned uploads and artifacts |
| Cloudflare Workers AI, Gemini, Groq | AI providers configured with each deployment owner's keys |

The existing OpenNext Cloudflare configuration is the first candidate for the application runtime. Verify it before considering an adapter change. The target backend is not present yet: no `supabase/functions/` source directory exists, and the connected Supabase project currently reports no deployed Edge Functions.

## Self-hosting and BYOK

The intended distribution model is self-hosted, bring-your-own-keys. Each customer will use their own Cloudflare account, Supabase project, provider accounts, domain and secrets. Do not configure customer deployments to consume Brilina's personal API keys or quotas.

The current `wrangler.jsonc` contains a project-specific Supabase URL and publishable key. These are public configuration values, not service secrets, but they must be parameterized before the deployment is reusable by customers. Never commit service-role keys, provider keys, OAuth secrets or encryption keys.

## Local development

Requirements: Node.js 22 or newer and pnpm 10.

```bash
pnpm install --no-frozen-lockfile
cp .env.example .env.local
# Fill in local credentials; never commit .env.local
pnpm dev
```

## Environment variables

The existing source uses these settings. Some are legacy migration settings and will be removed only after the replacement has been verified.

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Public Supabase publishable key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only privileged key; never expose to the browser |
| `CLOUDFLARE_ACCOUNT_ID` / `CLOUDFLARE_AI_API_TOKEN` | Cloudflare Workers AI API access |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Gemini conversational models |
| `GEMINI_API_KEY` | Gemini PDF extraction path |
| `GROQ_API_KEY` | Groq vision model |
| `TAVILY_API_KEY` | Web search |
| `REDIS_URL` | Optional Layerbase stream recovery |
| `VOICE_TRANSCRIPTION_ENABLED` | Server-controlled transcription feature flag |
| `NETLIFY_BACKGROUND_FUNCTION_URL` / `NETLIFY_WORKER_SECRET` | **Legacy:** current background dispatch dependency; replace in the backend migration |
| `GITHUB_OAUTH_CLIENT_ID` / `GITHUB_OAUTH_CLIENT_SECRET` | Optional GitHub OAuth |
| `GITHUB_TOKEN_ENCRYPTION_KEY` | Optional dedicated GitHub token encryption key |
| `GITHUB_AGENT_MAX_STEPS` | GitHub agent execution cap |
| `GITHUB_AGENT_ALLOW_WORKFLOW_EDITS` | Explicitly enables workflow-file edits |

All provider keys, service-role keys, OAuth secrets and encryption keys are server-side only. Do not prefix them with `NEXT_PUBLIC_`.

## Database and migrations

There are 11 SQL migration files in `supabase/migrations/`. Their presence in Git does not prove they are applied to a remote project. The live migration-history read failed during the Milestone 0 audit because the connected read-only database connection could not authenticate. Do not reset, reapply or alter live migrations until the live state has been verified.

The GitHub plugin migration is separately approval-gated in existing documentation. Preserve that restriction.

## Build and verification commands

- `pnpm test` — Node unit/contract tests.
- `pnpm lint` — ESLint.
- `pnpm typecheck` — TypeScript.
- `pnpm build` — native Next.js production build.
- `pnpm build:worker` — OpenNext Cloudflare Worker build.
- `pnpm preview` — local preview of the Worker output.
- `pnpm deploy` — deploys through Wrangler; do not use for production without explicit approval.

The current GitHub Actions workflow runs tests, lint, typecheck, native Next.js build and OpenNext Worker build. It does not currently build the Docker image, despite older documentation saying otherwise. The latest CI run on the audited main commit passed. CI success is not live deployment or end-to-end acceptance.

## Current migration status

- Cloudflare hosting: configuration exists; deployment acceptance unknown.
- Supabase Edge Functions backend: not implemented in repository or connected project.
- Netlify background worker: present in current source; legacy target.
- Vercel: existing source documentation/configuration; not the approved target.
- Supabase database migration state: unknown pending read-only connection repair.
- Production DNS, provider secrets and live user workflows: not verified by this audit.

## Licensing

The current repository LICENSE is MIT and names shadcn as the copyright holder. Review repository ownership, third-party notices, model terms and dependency licenses before commercial distribution or any license change.
