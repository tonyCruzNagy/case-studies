# 01 — Moving a product from Flutter web to Nuxt

## Context

The product was a salary-benchmarking SaaS whose main application was a Flutter web and desktop app, in production since 2021. By the time the rewrite started it held 3,745 commits and roughly 640 Dart source files. Behind it ran a Hono API on Bun over BigQuery, Firestore and Typesense. The marketing site was separate, on Astro.

## The problem

The application was one continuous surface with the marketing site, but it was built on two disconnected technologies: a canvas-rendered Flutter web app and a static Astro site. Three consequences mattered.

Search engines could not read the application. Every page inside it was invisible to organic search.

Moving between the marketing site and the app felt like leaving one product and entering another.

Everything the product needed next — data tables, charts, typed queries — had to be built against a smaller ecosystem.

## Constraints

A small team, an application that stayed in production the whole time, and an API that had to keep serving the old client while the new one was built.

## Options

Keep shipping on Flutter web and bolt on SEO workarounds. Embed the app inside the Astro site. Or rewrite the front end on the same stack as the marketing site.

## The decision

We rewrote the front end in Nuxt 4 and rebuilt the API surface around oRPC and Zod, so the contract is shared end to end. The reasons, in the order they mattered:

1. SEO. Real HTML, real routes, pages a crawler can index.
2. One visual and navigational language with the Astro landing, so moving between marketing and product is continuous.
3. Ecosystem. TanStack Table and TanStack Query, Nuxt UI, Tailwind and charting libraries I did not have to fight.
4. One stack front and back. That also made AI-assisted iteration faster, because the model had a single type vocabulary to work with.
5. Features the old client made expensive: Better Auth, an MCP server, typed queries.
6. Lower startup time and simpler hosting.

## What was built

A Turborepo monorepo — `apps/server`, `apps/web`, `packages/api`, `packages/db`, `packages/mcp` — on Nuxt 4 and Vue 3.5. Hono 4.13 with oRPC 1.16 and Zod 4. PostgreSQL with Drizzle, across 59 schema files and 117 migrations. Better Auth with the Stripe and MCP plugins. Cloud Build deploying to Cloud Run in europe-west1.

It now runs 212 typed procedures, 262 Vue components and 62 routes, with 1,223 test files across Vitest and Playwright.

## What it cost

Three months of work, with the product live the entire time. The expensive part was not the framework. It was rebuilding the interface one case at a time: Tailwind gave us the flexibility, but the work was making every screen coherent and mobile-first without a second design language drifting away from the first.

The other cost was discipline. We kept the legacy flows exactly as they were, including the ugly ones, because they were measured and we knew their numbers. Rewriting a flow that already works is how a three-month migration becomes a nine-month one.

## What I would do differently

Nothing on the stack. What I would avoid is the temptation to improve while migrating. Doing it "properly" would have meant a second design system, new flows, and features nobody had tested. We accepted an imperfect interface for three months so the product could keep earning, and that constraint is the reason it landed in three months instead of dragging.

What came out of it: more features than the product had ever had, faster shipping, Vitest and Playwright across the board, one typed TypeScript surface from database to component, Sentry wired end to end, Google One Tap working properly instead of working around it, and cookie and local storage handling that no longer needs a workaround.

**Stack:** Flutter · Dart · Nuxt 4 · Vue 3.5 · TypeScript · Hono · oRPC · Zod · PostgreSQL · Drizzle · Bun · Cloud Run
