# Historical Vercel-First Deployment Notes — Superseded

**Status:** Historical record only. This is not the approved deployment plan.

The Vercel-first direction documented here has been superseded by the approved architecture in:
- [Product Master Plan](PRODUCT_MASTER_PLAN.md)
- [Deployment Architecture](DEPLOYMENT_ARCHITECTURE.md)
- [Implementation Roadmap](NEXT_PHASE_PLAN.md)
- [Implementation Backlog](IMPLEMENTATION_BACKLOG.md)

## Current source state at audit baseline

The audited source still contains:
- `vercel.json` and Vercel-first documentation.
- `netlify.toml` and `netlify/functions/process-forge-job.mts`.
- Next.js 16 / React 19 app code and Vercel-oriented server routes.
- OpenNext Cloudflare adapter, `open-next.config.ts`, `wrangler.jsonc`, and Worker build/deploy scripts.
- Supabase Auth, PostgreSQL and private Storage integrations.

The presence of Cloudflare configuration does not prove a working Cloudflare deployment. The presence of Vercel/Netlify configuration does not make those platforms the approved future architecture.

## Superseded decisions

Do not use this document's Vercel-primary, Netlify-background-worker or four-batch Vercel migration instructions as the implementation target. The approved target is:
- Cloudflare Workers for application hosting and delivery.
- Supabase Edge Functions for backend APIs, provider orchestration and bounded job execution.
- Supabase PostgreSQL, Auth and Storage for application data and identity.
- Customer-owned provider keys and infrastructure for self-hosted BYOK distribution.

## Historical cautions retained

- Preserve private Supabase Storage and pass file references rather than binary payloads through application functions.
- Preserve native AI SDK streaming and cancellation.
- Preserve RLS and server-side authorization.
- Keep production DNS, secrets, paid services and live migrations unchanged until separately approved.
- Distinguish source presence, CI results, deployment status and authenticated live acceptance.

For current steps and gates, use [DEPLOYMENT_ARCHITECTURE.md](DEPLOYMENT_ARCHITECTURE.md) and [IMPLEMENTATION_BACKLOG.md](IMPLEMENTATION_BACKLOG.md).
