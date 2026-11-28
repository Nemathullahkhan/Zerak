# Zerak

Describe an automation in plain English, get an editable workflow, run it.

Tools like n8n and Zapier make you wire every integration by hand before anything runs. Zerak turns a natural-language prompt into a workflow you can edit on a visual canvas, then executes it with live per-node status.

## What it does

- **Natural-language workflow generation.** Type what you want automated; Claude (via the Vercel AI SDK, streamed) builds the workflow graph.
- **Visual DAG editor** built on React Flow. The workflow definition is stored separately from its execution.
- **Triggers:** manual, Google Form (webhook), Stripe (webhook), cron schedule.
- **Nodes:** OpenAI, Anthropic and Gemini, HTTP request, URL scraper, Discord, Slack, Gmail (send), plus If, Switch and Code logic nodes with branching.
- **Execution history** with per-run context and output panels, and real-time node status.
- **Encrypted credential store** (AES) referenced from nodes by id. Auth with email plus Google and GitHub OAuth (better-auth).

## How it works

```
tRPC mutation -> Inngest event -> executeWorkflow
                                   |-- topological sort (toposort, cycle detection)
                                   |-- executor registry: node type -> executor function
                                   '-- Handlebars templating passes context between nodes
```

- Execution is event-driven. Adding a node type means registering one new executor.
- Real-time status flows back to the editor through Inngest realtime channels.
- Code is organised by feature (`workflows`, `editor`, `executions`, `credentials`, `triggers`, `schedule`).

Full architecture notes, data flow, API reference and decision records: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Stack

Next.js 15, React 19, TypeScript, tRPC, Prisma with PostgreSQL (Neon), Inngest, React Flow, Jotai, React Query, better-auth, Vercel AI SDK (OpenAI, Anthropic, Google), Zod, Tailwind, shadcn/Radix UI.

## Run it locally

Prerequisites: Node.js 18.18+, a PostgreSQL database (Neon works), and an Inngest account or the local Inngest dev server.

```bash
git clone https://github.com/Nemathullahkhan/Zerak.git
cd Zerak
npm install
cp .env.example .env     # fill in the values (see below)
npx prisma migrate dev
npm run dev              # app on http://localhost:3000
npm run inngest:dev      # in a second terminal
```

Environment variables (see `.env.example`): `DATABASE_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, GitHub and Google OAuth ids and secrets, `ENCRYPTION_KEY` (64 hex chars: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`), and the AI provider keys for the nodes you use.

## Status

Built Feb to Mar 2026 as a solo project, 38 pull requests and 17 database migrations. First phase deployed on Vercel. There is no automated test suite yet, and cost estimation is planned, not built.
