# Madhatters Studio — Default Tech Stack

> Status: Proposed · Author: CTO · Date: 2026-05-24

---

## Stack Decisions

| Layer | Choice | Rationale | Rejected alternative |
|---|---|---|---|
| **Frontend framework** | Next.js (App Router) | File-based routing, RSC, and Vercel-native deployment collapse infra and DX into one tool; easy to swap the renderer later. | Remix — solid but narrower ecosystem and less Vercel-native CI integration. |
| **UI library** | shadcn/ui + Tailwind CSS | Copy-paste components mean zero runtime dependency lock-in; Tailwind keeps styling co-located and reversible. | Chakra UI — heavier runtime bundle and harder to eject individual components. |
| **Backend / runtime** | Next.js API routes + Vercel Edge/Serverless Functions | No separate server to operate; scales to zero; edge runtime available for low-latency paths without extra infra. | Express on Railway — adds a separate service to manage before we know load patterns. |
| **Hosting** | Vercel | MCP-native (we have direct deploy access), preview deployments per PR, zero-config SSL and CDN. | Fly.io — better for long-running containers but overkill until we have stateful workloads. |
| **Database** | Supabase (Postgres) | MCP-native, gives us Postgres + realtime + storage in one; branching lets each PR test against an isolated DB. | PlanetScale — MySQL dialect and no storage layer means we'd still need a separate file store. |
| **Auth** | Supabase Auth (built-in) | Already bundled with Supabase; supports social OAuth, magic links, and RLS without a separate service. | Auth0 — better for enterprise SSO later but introduces a paid dependency before we have users. |
| **CI/CD** | GitHub Actions + Vercel bot | GHA handles lint/test/type-check; Vercel bot auto-deploys previews and production on merge; zero additional setup. | CircleCI — more configurable but adds cost and config overhead we don't need yet. |
| **Observability** | Vercel Analytics (Web Vitals) + Sentry (errors) | Vercel Analytics is zero-config for core web vitals; Sentry free tier covers error tracking with source maps out of the box. | Datadog — excellent but expensive and operationally heavy for an early-stage studio. |

---

## Guiding Principles

- **Shipping speed over optimization** — every choice above has a free tier and zero-config path to first deploy.
- **Reversibility** — Supabase is standard Postgres; Next.js is portable; shadcn components are owned by the repo.
- **MCP leverage** — Supabase and Vercel are both MCP-connected, meaning agents can inspect logs, run migrations, and trigger deploys directly from the issue board.

---

## Revisit Triggers

- Dedicated backend service → when we need persistent WebSocket connections or background workers.
- Separate auth provider → when enterprise SSO (SAML/SCIM) becomes a sales requirement.
- Managed observability (Datadog/Grafana Cloud) → when we have >1 service and need cross-service tracing.
