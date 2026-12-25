<div align="center">

<img src="docs/banner.svg" alt="NEXORA — your conversations, your intelligence, your AI" width="900" />

# NEXORA

**Your conversations. Your intelligence. Your AI.**

A personal conversation-intelligence platform that learns how *you* write, remembers what
matters, and drafts replies in your own voice through your own AI provider key.

[**Live app**](https://nexora-zeta-red.vercel.app) · [Features](#what-it-actually-does) · [Architecture](#architecture) · [Setup](#getting-started) · [Tests](#testing) · [Report a bug](../../issues)

![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-HNSW-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![License MIT](https://img.shields.io/badge/License-MIT-8b5cf6?style=for-the-badge&logo=opensourceinitiative&logoColor=white)

</div>

<p align="center">
  <img src="docs/landing.webp" alt="NEXORA landing page" width="820" />
  <br />
  <sub>The landing page — dark-first with the iridescent fluid hero artwork</sub>
</p>

## What it actually does

| Capability | How it works | Provider |
|---|---|---|
| **Import WhatsApp exports** | Parses iOS/Android `.txt` exports with a single-pass parser. Handles 36k-message files, system banners, multi-line bodies, bidi text, and an owner whose display name is an invisible codepoint. Reports exactly what was parsed before anything is written. | built-in |
| **Learn your writing style** | Derives tone, formality, emoji rate and openers from the messages you have actually sent. | your key |
| **Remember what matters** | Extracts durable facts (dates, people, preferences, commitments) with a confidence score and a provenance label. Every memory is editable and deletable. | your key |
| **Search by meaning** | Every message is embedded into a vector; retrieval is cosine similarity over pgvector with an HNSW index. "The place with the squeaky camera" finds the chat without a keyword match. | your key |
| **Draft replies** | Generates from the real conversation plus your style profile. Nothing is sent without you reading it. | your key |
| **Away mode** | Holds replies inside a window and a rule set; you approve or discard each one from a queue. | your key |
| **Live personal WhatsApp** | Links your own number as a linked device — no exports. Messages arrive as they are sent; NEXORA can answer in your voice. Groups are stored, never auto-answered. | your machine |

> **No simulated data anywhere.** Every number on screen comes from a row in your database or a
> live API response. When a feature cannot run — no key configured, relay not running — the UI
> says so instead of showing a plausible fake.

---

## Architecture

```
Browser ──► Next.js App Router (RSC + Server Actions)
                │
                ├─► Supabase Auth ................. SSR cookies via @supabase/ssr
                ├─► Postgres 17 ................... RLS on all 15 tables
                │     └─ pgvector + HNSW ......... semantic search
                └─► Provider adapter ............. OpenAI / Anthropic / Google / OpenAI-compatible
                      └─ your key, AES-256-GCM at rest, server-only master key
```

**Design decisions worth knowing**

- **Your key stays yours.** Credentials are encrypted with AES-256-GCM before they touch the
  database and are never returned to the browser. Every provider call happens server-side.
- **The import is stateless.** The two-step wizard re-sends the file on confirm rather than
  holding a server-side draft, because on serverless each request can land on a different
  instance. Parsing 1.8 MB costs ~0.5 s.
- **`(conversation_id, message_hash)` is unique.** Re-importing the same export is safe: it
  adds new messages and reports the rest as duplicates instead of erroring.
- **Errors stay local.** `app/error.tsx` keeps the shell and offers recovery, so one failing
  query cannot replace the whole application with a crash screen.

---

## Getting started

```bash
git clone https://github.com/waraadil/NEXORA.git
cd NEXORA
npm install
cp .env.example .env.local     # fill in the values below
npm run dev                    # http://localhost:3000
```

**Environment**

| Variable | Required | Purpose |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | yes | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | yes | Public anon key (RLS enforces access) |
| `SUPABASE_SERVICE_ROLE_KEY` | yes | Server-only; bypasses RLS for admin operations |
| `NEXORA_ENCRYPTION_KEY` | yes | 64 hex chars — AES-256-GCM master key |
| `NEXT_PUBLIC_APP_URL` | prod | Absolute URL used for OAuth redirects |
| `NEXORA_AGENT_URL` | WhatsApp | Public URL of your hosted agent |
| `NEXORA_AGENT_SECRET` | WhatsApp | Shared secret; same value on both sides |

Generate a key with `openssl rand -hex 32`.

### Live WhatsApp (optional)

NEXORA links a personal number through an always-on agent, the same mechanism as
WhatsApp Web's linked devices. It holds the WhatsApp session and talks to NEXORA
over outbound HTTPS only, so it needs no public address, no open port and no
firewall rule.

Pairing happens entirely in **Integrations → Personal WhatsApp**: type your
number, acknowledge the risks, and press *Create pairing code*. The code appears
on the page — you type it into WhatsApp. Nothing to install, nothing to run in a
terminal, no shell command anywhere.

Deployment is one blueprint: [`render.yaml`](render.yaml) at the repository root
creates the service and its persistent disk on Render. See
[`relay/HOSTING.md`](relay/HOSTING.md) for the walk-through or a systemd unit for
your own VPS. The app then needs two variables — `NEXORA_AGENT_URL` and
`NEXORA_AGENT_SECRET`.

> ⚠️ Automating a personal WhatsApp account breaks WhatsApp's Terms of Service
> and can get the number permanently banned. The app requires explicit consent
> and warns before pairing. See [`relay/README.md`](relay/README.md). The
> official Business Cloud API path is built in and carries no such risk.

---

## Testing

The suites run against a real Supabase project and a real provider key — there are no mocks.

```bash
npx tsc --noEmit                        # types
npm run build                           # production build

npx tsx scripts/test-parser.ts          # 21 checks — WhatsApp parser
node scripts/test-column-lockdown.mjs   #  8 checks — RLS + encryption at rest
node scripts/test-semantic.mjs          # 10 checks — pgvector retrieval
node scripts/test-auth-e2e.mjs          # 27 checks — auth flows end to end
node scripts/test-auth-pages.mjs        # 17 checks — auth page behaviour
node scripts/test-ui.mjs                # 27 checks — layout, a11y, theme, mobile
node scripts/test-provider-live.mjs     # 21 checks — live provider calls
node scripts/test-relay.mjs             # 46 checks — relay HTTP path (+2 agent skips)
node scripts/test-agent-loop.mjs        # 19 checks — the hosted agent contract
node scripts/test-agent-resume.mjs      # 16 checks — resume after a diskless restart
node scripts/test-relay-binary.mjs      #  4 checks — the shipped agent vs real WhatsApp
node scripts/test-agent.mjs             #  9 checks — the whole flow in a real browser
```

Point any browser suite at a running server with `NEXORA_BASE=http://127.0.0.1:3100`.

`test-relay.mjs` pairs a throwaway account through the UI, asserts that a real
pairing code renders **in the page** and that no shell command is shown, pushes
messages over the real HTTP API, checks attribution and dedupe, generates an
actual AI reply, holds it at the approval gate, releases it, delivers it, and
revokes access. `test-agent-loop.mjs` drives the agent's own endpoints in the
agent's order and asserts the durable token upgrade, a live AI reply round trip,
and that a revoke is distinguishable from a bad token.
`test-relay-binary.mjs` drives the shipped agent against real WhatsApp and
asserts a live pairing code is issued, then that the UI stays honest until the
code is typed on the phone. `test-agent.mjs` is the browser end-to-end: login,
consent, code in the page, no shell command anywhere. `test-agent-resume.mjs`
erases the agent's directory and proves the link comes back from the app alone —
the property that lets the agent run on a host with no disk.

`test-relay.mjs` covers the relay *HTTP* path, which must run against a server
with **no** agent attached; it refuses to run otherwise (an agent claims approved
replies on its own poll loop, which is correct behaviour and would make the
relay-side assertions unreachable).

**Current status (local, 2026-11-12): 168 checks passing, 0 failing** — relay 46
(+2 agent-only skips), agent end-to-end 9, agent loop 19, resume 16, parser 21,
lockdown 8, binary 4, semantic 10, UI 28, auth-pages 17. `test-relay.mjs` and
`test-agent-resume.mjs` need a server; `test-agent.mjs` and
`test-relay-binary.mjs` also need an agent process.

---

## Project layout

```
relay/                          live WhatsApp relay — linked device, runs on your machine
src/
├── app/
│   ├── (auth)/                 sign-in, sign-up, forgot-password, OAuth callback
│   ├── api/whatsapp/           Cloud API webhook + relay endpoints
│   ├── conversations/          list, transcript, import wizard
│   ├── contacts/ memory/ away/ assistant/ settings/ integrations/
│   ├── error.tsx               per-route boundary — failures stay local
│   └── global-error.tsx        last-resort boundary with an escape hatch
├── components/
│   ├── app-shell.tsx           glass sidebar, mobile top bar and bottom nav
│   └── ui/                     buttons, cards, fields, badges
├── lib/
│   ├── whatsapp/parser.ts      the export parser, with a regression suite
│   ├── whatsapp/relay-sync.ts  attribution + dedupe for live messages
│   ├── whatsapp/auto-reply.ts  the reply brain and every guard rail around it
│   ├── text/names.ts           blank/invisible display-name handling
│   ├── ai/                     provider adapters + prompt construction
│   └── supabase/               server, client and admin clients
└── middleware.ts               route protection and onboarding gate
```

---

## Design

Dark-first, built around iridescent fluid artwork, glass panels and editorial type.

- **Surface language** — near-black ink (`#050208`) with violet light pooling under the fold;
  panels are hairline-rimmed glass that pick up the glow behind them.
- **Type** — Sora for display and oversized section numerals, Inter for body.
- **Motion** — slow drift and breathe on the artwork, a marquee for the trust strip. Every
  animation is disabled under `prefers-reduced-motion`.
- **Light mode is a full citizen** — the toggle is three-state (light / dark / system), and dark
  is the default for visitors who have not chosen.

---

## License

MIT — see [LICENSE](LICENSE).
