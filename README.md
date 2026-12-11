# Web Scraper: Visual Workflow Automation

Design web-scraping jobs by dragging nodes onto a canvas, then run them on demand or on a cron schedule. Each run happens in a headless browser, and you're billed in credits per task.

**Live demo:** https://web-scraper-psi-steel.vercel.app

## Features

- **Drag-and-drop editor** built on React Flow. Connect typed inputs and outputs between nodes. The editor validates the graph before it runs and highlights missing inputs.
- **12 task types** run in Puppeteer:
  - Browser: launch browser, navigate to URL, page to HTML
  - Page actions: click element, fill input, wait for element, scroll to element
  - Extraction: extract text with Cheerio, **extract data with AI** (OpenAI)
  - JSON: read property from JSON, add property to JSON
  - Output: deliver via webhook
- **Execution engine** turns the graph into an ordered plan of phases. It runs each phase in order, keeps the browser and page shared between them, and records inputs, outputs and logs for each phase.
- **Scheduling**: publish a workflow and set a cron expression. A cron endpoint finds workflows that are due and starts them through an execute endpoint protected by a bearer secret.
- **Run history**: see each execution's phase timeline, status, credits used and logs.
- **Credentials vault**: API keys are encrypted with AES-256-CBC before they're stored.
- **Credit billing** with Stripe Checkout: three credit packs, a webhook that adds credits, and downloadable invoices.
- **Analytics dashboard**: execution success rate, credits used and run stats by period.
- **Auth** with Clerk, and light and dark themes.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 14 (App Router, Server Actions), TypeScript, Tailwind CSS, shadcn/ui, TanStack Query, React Flow, Recharts |
| Backend | Next.js route handlers, Prisma, PostgreSQL |
| Scraping | Puppeteer, Cheerio, OpenAI API |
| Payments and auth | Stripe, Clerk |
| CI | GitHub Actions: lint, type check and build on every push and PR |

## How it works

```
Editor (React Flow) ──save──▶ Workflow definition (JSON in Postgres)
                                      │
                        publish ──▶ execution plan (phases)
                                      │
      Run button / cron endpoint ──▶ executeWorkflow()
                                      │
            for each phase: executor from registry ──▶ Puppeteer / Cheerio / OpenAI / webhook
                                      │
                    phase status, logs, credits ──▶ Postgres ──▶ run viewer
```

Each task type has two parts: a definition in `lib/workflow/task/` (its inputs, outputs and credit cost) and an executor in `lib/workflow/executor/`. To add a task, add one of each and register them.

## Run locally

```bash
git clone https://github.com/avikumar0/web-scraper.git
cd web-scraper
npm install
# create a .env file with the variables below
npx prisma migrate dev
npm run dev
```

Environment variables:

```
DATABASE_URL=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_APP_URL=http://localhost:3000
API_SECRET=            # protects the cron and execute endpoints
ENCRYPTION_KEY=        # 32-byte hex key for the credentials vault
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
STRIPE_SMALL_PACK_PRICE_ID=
STRIPE_MEDIUM_PACK_PRICE_ID=
STRIPE_LARGE_PACK_PRICE_ID=
```
