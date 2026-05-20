# Architecture decisions

## Why App Router (not Pages Router)?
Server Components reduce client bundle size and allow direct DB access without an API layer. Pages Router is in maintenance mode; new projects should not start there in 2026.

## Why Server Actions (not REST/tRPC)?
- No API surface to version, document or test separately
- End-to-end types without code generation
- Built-in CSRF, request deduplication, and revalidation primitives
- tRPC would add a layer of abstraction we don't need at this scale

## Why Prisma (not Drizzle)?
Prisma's DX (migrate, studio, generated types) outweighs Drizzle's raw SQL benefits for a CRUD-heavy app. Prisma is also more commonly tested in interviews.

## Why JWT sessions?
Auth.js middleware runs on the Edge runtime, where Prisma's Node-only client cannot run. Database sessions would require an Edge-compatible client. JWT avoids the issue with no real downside for this app size.

## Why no global client store?
React Server Components keep server state on the server. `useOptimistic` + Server Actions cover the few client interactions (votes, comments). Adding Zustand or Redux here would be cargo-cult.

## Why shadcn/ui (not MUI/Chakra)?
Components are copied into the codebase, fully editable, with no library lock-in. The aesthetic is also closer to what modern SaaS products look like in 2025–2026.