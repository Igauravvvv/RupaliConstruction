# Rupali Construction | Budget estimator and project catalogue

[Live website](https://rupaliconstruction.com) · [Estimator](src/components/ConstructionEstimator.tsx) · [API router](server/router.ts) · [Database schema](db/schema.ts)

I built and launched this site as the sole developer. A homeowner can browse completed work, compare material specifications and estimate a construction budget before asking for a quote.

![Rupali Construction project homepage](https://raw.githubusercontent.com/Igauravvvv/Igauravvvv/main/rupaliconstruction.png)

## How the estimate works

The estimator combines plot area, floor count, location, foundation and material choices. To explore a trade-off, keep the plot and location fixed, change one specification and compare the resulting budgets. The estimate is a planning aid. A final quotation still depends on the actual scope of work.

## Implementation guide

| Area | Where to start |
| --- | --- |
| Customer interface | [React and TypeScript components](src/components) and [page sections](src/sections) |
| Projects and contact requests | [Project router](server/project-router.ts) and [contact router](server/contact-router.ts) |
| Sign-in | [Google](server/google-auth-router.ts) and [local authentication](server/local-auth-router.ts) |
| Data | [Drizzle schema](db/schema.ts), [relations](db/relations.ts) and [migrations](db/migrations) |
| Public content | [Cache](server/public-content-cache.ts) and [SEO rendering](server/seo-prerender.ts) |

The Vite frontend calls tRPC procedures served through Hono. The server handles application data and authentication. The [API entry point](api/index.ts) connects the deployed routes to the backend.

## Run locally

Use pnpm with the checked-in [lockfile](pnpm-lock.yaml). Start with [.env.example](.env.example) and use an isolated development database and storage account for backend workflows.

~~~sh
pnpm install
pnpm dev
~~~

## Checks

~~~sh
pnpm check
pnpm test
pnpm build
~~~

Vitest coverage includes [local authentication](api/local-auth-router.test.ts), [responsive images](api/responsive-images.test.ts) and [local SEO](api/local-seo.test.ts). For a manual check, compare two estimates with different floor counts, open a project detail page and verify the layout on a phone-sized screen.
