# Brilina Forge AI — Deployment Architecture

**Status:** Approved target architecture; not yet fully implemented or runtime-verified.  
**Current source baseline:** `main` at `021e21ee5209cebcfb5686c625072711235cad12`.

## Target deployment roles

| Platform | Approved responsibility | Current repository state |
|---|---|---|
| Cloudflare Workers | Next.js application hosting/runtime, static assets, routing, CDN, custom domain and HTTPS | OpenNext/Wrangler configuration and scripts exist; deployment acceptance is unknown |
| Supabase Edge Functions | Backend API, authorization, AI orchestration, provider adapters, bounded execution and job dispatch | No functions source in repository; connected project reports no deployed functions |
| Supabase PostgreSQL | Users' application data, conversations, messages, preferences, usage, jobs, task graphs, events and checkpoints | 11 migration files exist; live migration state could not be read |
| Supabase Auth | User identity, sessions, verification, password recovery and authorization foundation | Supabase SSR auth integration exists in source; live configuration unverified |
| Supabase Storage | Private user-owned files and artifacts | Private upload/audio flows exist in source; live bucket/policies unverified |
| AI providers | Cloudflare Workers AI, Gemini, Groq; later optional providers after evaluation | Existing Cloudflare/Gemini/Groq model paths are partial; secrets are server-side |

## Request flow

1. The browser loads the Next.js application from Cloudflare.
2. The user authenticates through Supabase Auth.
3. The UI calls the approved backend API contract.
4. Supabase Edge Functions validate the user token and authorization before any privileged operation.
5. Edge Functions coordinate provider adapters and read/write user-owned data through Supabase.
6. Short conversational requests may stream directly from the backend to the browser using HTTP streaming/SSE.
7. Longer work is represented as durable jobs with bounded execution steps, persisted checkpoints and events.
8. Supabase Realtime may synchronize persisted status and message changes. It is not a replacement for the model response stream.
9. Private files are uploaded to Supabase Storage using authenticated, user-scoped paths and are processed only after ownership validation.

## Migration principles

- The current application is Vercel-documented and contains Netlify background execution. Treat this as the current source state, not the approved future design.
- Preserve existing UI, Supabase Auth, conversations, storage and working provider adapters.
- Migrate backend responsibilities in vertical slices. Do not move every route at once.
- Define one authoritative backend for each capability; remove old Vercel/Netlify dependencies only after the replacement passes acceptance.
- Keep Cloudflare Workers AI as a provider API, not a mandatory binding dependency for all backend code.
- Do not assume Supabase Edge Functions can host an unlimited background worker. Verify current execution limits and supported durable scheduling/queue mechanisms before selecting the job design.
- Keep user data, provider secrets and authorization checks within the customer's own deployment.

## OpenNext decision

The repository already uses `@opennextjs/cloudflare`, `open-next.config.ts` and `wrangler.jsonc`. First build and preview this existing path with the current Next.js version. Official Cloudflare documentation lists response streaming and most major Next.js features as supported by OpenNext, while recommending vinext for new applications and using OpenNext to maintain existing applications. Therefore, do not replace the adapter before a compatibility test.

References:
- [Cloudflare OpenNext guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/opennext/)
- [OpenNext for Cloudflare documentation](https://opennext.js.org/cloudflare)
- [OpenNext getting started](https://opennext.js.org/cloudflare/get-started)

## Environment and secrets

Customer-specific public build configuration:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`

Server-side secrets, configured in the appropriate Cloudflare/Supabase secret stores:
- `SUPABASE_SERVICE_ROLE_KEY` (only where unavoidable; prefer user-scoped access where possible)
- `CLOUDFLARE_AI_API_TOKEN`
- `GOOGLE_GENERATIVE_AI_API_KEY`
- `GEMINI_API_KEY`
- `GROQ_API_KEY`
- `TAVILY_API_KEY`
- GitHub OAuth/token encryption secrets and email provider credentials when enabled.

Never put service-role keys, provider keys, OAuth secrets or encryption keys in `wrangler.jsonc`, `NEXT_PUBLIC_*` variables or committed files. The existing `wrangler.jsonc` contains a customer-specific Supabase URL and publishable key; parameterize these for BYOK deployment before distribution.

## Deployment and migration gates

No production DNS changes, secret changes, paid provisioning, live database migrations or production cutover are authorized by this document alone.

Before cutover:
- Verify the existing OpenNext build and preview.
- Verify auth cookie/session behavior on the Cloudflare application domain.
- Verify streaming, cancellation, API routing and private file references.
- Deploy and test a minimal authenticated Supabase Edge Function.
- Confirm database migration history and RLS/storage policies read-only.
- Test one complete request through the new backend.
- Replace Netlify background dispatch only after durable execution is proven.
- Record rollback and data compatibility procedures.
