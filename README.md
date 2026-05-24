# Madhatters Studio

Next.js app — engineering foundation for the Madhatters Studio product.

## Stack

| Layer | Choice |
|---|---|
| Framework | Next.js 15 (App Router) |
| Styling | Tailwind CSS |
| Hosting | Vercel |
| Database | Supabase (Postgres) — not yet wired |
| CI | GitHub Actions |

See [STACK.md](./STACK.md) for full rationale (MAD-2).

## Local development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start dev server |
| `npm run build` | Production build |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript type-check (no emit) |

## Environment variables

No required env vars for the hello-world. Future additions:

| Variable | Description | Where to set |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL | Vercel project settings → Environment Variables |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key | Vercel project settings → Environment Variables |

**Never commit `.env.local` or any file containing secrets.**

## CI / CD

GitHub Actions runs on every push and pull request to `main`:
1. Lint (`npm run lint`)
2. Type-check (`npm run typecheck`)
3. Build (`npm run build`)

Vercel auto-deploys `main` to production and opens a preview deployment for every PR.

## Secrets handling

- Store secrets in Vercel → Project Settings → Environment Variables.
- For local dev, copy `.env.local.example` (when it exists) to `.env.local` — never commit the copy.
- `.env.local` is in `.gitignore`; CI reads secrets from GitHub Actions secrets.
