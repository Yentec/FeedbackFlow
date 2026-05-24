<div align="center">

# FeedbackFlow

**Collect, prioritize, and ship product feedback.**
A minimalist open-source alternative to Canny / Frill.

[Live demo](https://feedbackflow-deploy.vercel.app/) · [Public board](https://feedbackflow-deploy.vercel.app/b/demo) · [Roadmap](https://feedbackflow-deploy.vercel.app/b/demo/roadmap)

> Demo account: `demo@feedbackflow.app` (magic link, no password)

[![CI](https://github.com/Yentec/FeedbackFlow/actions/workflows/ci.yml/badge.svg)](https://github.com/Yentec/FeedbackFlow/actions)
![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Next.js](https://img.shields.io/badge/Next.js-16-black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-blue)

![Screenshot](./docs/hero.png)

</div>

---

## Features

- **Public feedback board** — share a link, collect ideas
- **One-click upvote** with optimistic UI (`useOptimistic`)
- **Comments** on each post
- **Status workflow**: Open → Planned → In Progress → Done / Rejected
- **Public roadmap** auto-generated from post statuses
- **Admin dashboard** with stats, top posts, status breakdown
- **Auth**: GitHub OAuth + magic link (Resend)
- **SEO**: dynamic OG images per board, sitemap, robots
- **Privacy toggle** to switch a board to private
- **TypeScript strict** + Zod validation everywhere
- **Server Actions** (no REST API to maintain)

## Stack

| Layer       | Choice                                |
| ----------- | ------------------------------------- |
| Framework   | Next.js 16 (App Router, RSC)          |
| Language    | TypeScript (strict, noUncheckedIndex) |
| Auth        | Auth.js v5 (GitHub + Resend)          |
| Database    | PostgreSQL on Neon (serverless)       |
| ORM         | Prisma                                |
| Validation  | Zod                                   |
| Styling     | Tailwind v4 + shadcn/ui               |
| Email       | Resend                                |
| Deployment  | Vercel                                |
| Testing     | Vitest + Playwright                   |
| CI          | GitHub Actions                        |

## Screenshots

| Public board                  | Roadmap                   |
| ----------------------------- | ------------------------- |
| ![](./docs/board.png)         | ![](./docs/roadmap.png)   |

| Admin dashboard               | Post detail               |
| ----------------------------- | ------------------------- |
| ![](./docs/dashboard.png)     | ![](./docs/post.png)      |

## Architecture
```
├── app/                  # App Router (routes, layouts, loading, error, OG)
│   ├── (auth)/           # public auth pages
│   ├── (dashboard)/      # protected admin pages
│   └── b/[slug]/         # public board + roadmap + post detail
├── components/
│   ├── ui/               # shadcn primitives
│   ├── posts/ board/ shared/  # domain components
├── lib/
│   ├── auth.ts           # Auth.js config
│   ├── db.ts             # Prisma singleton
│   └── validators/       # shared Zod schemas
└── server/
    ├── actions/          # Server Actions (mutations)
    └── queries/          # Read functions for Server Components
```
**Key decisions** — see [docs/decisions.md](./docs/decisions.md) for the full log.

- **Server Actions over REST**: types end-to-end, less boilerplate, fewer files
- **JWT sessions**: required for Auth.js middleware on the Edge runtime
- **Prisma over Drizzle**: better interview signal, mature DX
- **No global client store**: RSC + Server Actions remove the need

## Getting started

Prerequisites: Node 20+, npm, a free [Neon](https://neon.tech) database, a free [Resend](https://resend.com) account, and a [GitHub OAuth app](https://github.com/settings/developers).

```bash
git clone https://github.com/Yentec/FeedbackFlow.git
cd feedbackflow
npm install
cp .env.example .env.local
# fill in DATABASE_URL, AUTH_SECRET, AUTH_GITHUB_*, AUTH_RESEND_KEY, EMAIL_FROM, CRON_SECRET

npm run db:migrate
npm run db:seed
# Demo account: demo@feedbackflow.app
npm run dev
```

Then visit `http://localhost:3000` and `http://localhost:3000/b/demo`.

### Generate `AUTH_SECRET` & `CRON_SECRET`

```bash
openssl rand -base64 32  # AUTH_SECRET
openssl rand -base64 32  # CRON_SECRET
```

## Scripts

```bash
npm run dev          # dev server
npm run build        # production build
npm run lint         # ESLint
npm run typecheck    # tsc --noEmit
npm test             # Vitest
npm run db:migrate   # apply migrations
npm run db:seed      # seed the demo board
npm run db:studio    # browse the DB
```

## Testing

```bash
# Unit tests (Vitest) — Server Actions, validators
npm test

# E2E tests (Playwright) — full user flows
# Requires a separate Neon branch — set DATABASE_URL in .env.test
npm run e2e:db:reset     # reset DB + seed (destructive)
npm run test:e2e         # run Chromium against a fresh build
npm run test:e2e:ui      # interactive mode
```

The e2e suite covers:

- **Happy path**: sign in → create post → vote → comment
- **Authorization**: guests redirected, private boards return 404
- **Admin actions**: status changes, post deletion, propagation to public board and roadmap

Both suites run on every PR in [CI](.github/workflows/ci.yml).

## Deploy

One-click deploy on Vercel:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Yentec/FeedbackFlow.git)

You will need to set all production environment variables from `.env.example` in the Vercel project. E2E-specific variables (local Postgres, test secrets) are in `.env.test.example`.

## Roadmap

Out of scope for this MVP, but tracked as issues:

- Stripe billing
- Multi-user teams per board
- Slack / Discord webhooks on new post
- Email digests
- i18n (FR / EN)
- Full-text search

## License

MIT — see [LICENSE](./LICENSE).