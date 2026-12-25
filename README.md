<div align="center">

<img src="docs/banner.svg" alt="NEXORA — your conversations, your intelligence, your AI" width="900" />

# NEXORA

**Your conversations. Your intelligence. Your AI.**

A personal conversation-intelligence platform that learns how *you* write, remembers what matters, and drafts replies in your own voice — through your own AI provider key.

[**Live app**](https://nexora-zeta-red.vercel.app) · [What it does](#what-it-does) · [How it works](#how-it-works) · [Privacy](#privacy--guardrails) · [FAQ](#faq) · [Tech](#tech)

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

## What is NEXORA?

NEXORA is a personal conversation-intelligence platform for your own WhatsApp chats. Import a chat export and it learns how you write, remembers facts that matter, lets you search conversations by meaning, and drafts replies in your own voice.

You can use it with exported chats only, or link your own WhatsApp number as a linked device for live messages. Either way, **you bring your own AI provider key** — NEXORA never bundles one.

> **No simulated data anywhere.** Every number on screen comes from a row in your database or a live API response. When a feature cannot run — no key configured, relay not running — the UI says so instead of showing a plausible fake.

## What it does

- **Import WhatsApp exports** — parses iOS and Android `.txt` exports in one pass. It handles large archives, system banners, multi-line messages, bidi text and display names that are invisible characters. You see exactly what was parsed before anything is written.
- **Learn your writing style** — works out your tone, formality, emoji rate and openers from the messages you have actually sent, not from a generic prompt.
- **Remember what matters** — extracts durable facts such as dates, people, preferences and commitments, each with a confidence score and a provenance label. Every memory can be edited or deleted.
- **Search by meaning** — every message is embedded into a vector and stored in pgvector with an HNSW index. Search for "the place with the squeaky camera" and find the conversation without matching a keyword.
- **Draft replies** — writes suggestions from the real conversation plus your style profile, in more than one tone. Nothing is sent until you read it.
- **Away mode** — holds replies inside a time window and rule set; you approve or discard each one from a queue.
- **Live personal WhatsApp** — links your own number as a linked device so messages arrive as they are sent. Groups are stored, never auto-answered.

## Live personal WhatsApp

The optional live mode links your number through an always-on agent, the same mechanism as WhatsApp Web's linked devices. Pairing happens entirely in the app: open **Integrations → Personal WhatsApp**, enter your number, acknowledge the risks, and enter the code shown in NEXORA on your phone.

| | |
|---|---|
| **Reads** | Messages sent to you and from you while it is running |
| **Sends** | AI replies and anything you approve in NEXORA |
| **Never reads** | History from before you linked (import a `.txt` export for that), encrypted backups, your password or 2FA |
| **Never sends** | Auto-replies in group chats — groups are stored, never answered |
| **Stores** | Your WhatsApp session stays on the agent host, not on a shared server |

Auto-reply is off until you switch it on and works in one-to-one chats only. Guard rails are enforced server-side: one reply per incoming message, stands down if you already replied from your phone, hourly rate limits, a short delay before sending, blocks commitments/OTPs/passwords, pauses itself after repeated send failures, and an **Ask me before sending** mode that holds drafts for approval.

> ⚠️ Automating a personal WhatsApp account breaks WhatsApp's Terms of Service and can get the number permanently banned. NEXORA requires explicit consent and warns before pairing. If you need WhatsApp connectivity without that risk, the built-in **WhatsApp Business Cloud API** path is official and cannot touch your personal number.

## How it works

1. **Import** a WhatsApp `.txt` export, or connect your number for live messages.
2. **Confirm** which messages are yours so style profiles and memories are attributed correctly.
3. **Explore** a contact: writing style, conversation summary, topics, plans, open threads and evidence-backed memories.
4. **Ask** for a reply draft or turn on Away mode. Suggestions stay in your workspace until you copy or approve them.
5. **Search** across your chat history by meaning, without needing the exact words.

## Privacy & guardrails

- **Your key stays yours.** AI provider credentials are encrypted with AES-256-GCM before they touch the database and are never returned to the browser. Every provider call happens server-side.
- **Account isolation.** Postgres Row Level Security is enabled on every table, so one account cannot read another account's contacts, messages or memories.
- **Safe re-imports.** Re-importing the same export is safe: `(conversation_id, message_hash)` is unique, so new messages are added and duplicates are reported instead of erroring.
- **Explicit consent for live mode.** Personal WhatsApp linking requires ticking the risk acknowledgement. You can disconnect at any time, and group chats are never auto-answered.
- **Honest UI.** If a feature cannot run, NEXORA explains what is missing instead of showing fake demo data.

## Design

Dark-first, built around iridescent fluid artwork, glass panels and editorial type.

- **Surface language** — near-black ink (`#050208`) with violet light pooling under the fold; panels are hairline-rimmed glass that pick up the glow behind them.
- **Type** — Sora for display and oversized section numerals, Inter for body.
- **Motion** — slow drift and breathe on the artwork, a marquee for the trust strip. Every animation is disabled under `prefers-reduced-motion`.
- **Light mode is a full citizen** — the toggle is three-state (light / dark / system), and dark is the default for visitors who have not chosen.

## FAQ

<details>
<summary><b>Do I need my own AI key?</b></summary>

Yes. NEXORA does not include an AI key. Importing and parsing work without one, while style learning, memories, semantic search and reply drafting use the provider key you connect.

</details>

<details>
<summary><b>Which AI providers can I use?</b></summary>

NEXORA works with OpenAI, Anthropic, Google and any OpenAI-compatible provider. Keys are encrypted at rest and only used from the server.

</details>

<details>
<summary><b>Does NEXORA send messages automatically?</b></summary>

Reply drafts never send on their own — they wait for you to read or copy them. Live WhatsApp auto-reply is off by default, only works in one-to-one chats, and can be set to ask for your approval before sending.

</details>

<details>
<summary><b>Can I use it without linking my WhatsApp?</b></summary>

Yes. You can import exported chat files and use the full analysis and drafting workspace without connecting a number.

</details>

<details>
<summary><b>What happens in group chats?</b></summary>

In live mode, group messages are stored but never auto-answered.

</details>

<details>
<summary><b>Is connecting my number safe?</b></summary>

Linking a personal number uses an unofficial automation path that can breach WhatsApp's terms and risk a ban — NEXORA shows that warning and requires consent before pairing. The official WhatsApp Business Cloud API path is also built in and carries no such risk.

</details>

<details>
<summary><b>Is my data private?</b></summary>

Your messages and memories live in Postgres behind Row Level Security, scoped to your account. Provider keys are encrypted with AES-256-GCM before storage and are never returned to the browser.

</details>

## Tech

| Layer      | Choice                                                                 |
| ---------- | ---------------------------------------------------------------------- |
| Framework  | Next.js 16 (App Router, RSC + Server Actions), React 19, TypeScript    |
| Styling    | Tailwind CSS 4                                                         |
| Auth + DB  | Supabase Auth, Postgres 17 with Row Level Security                     |
| Search     | pgvector with an HNSW index                                            |
| AI         | OpenAI, Anthropic, Google and OpenAI-compatible adapters — your key    |
| Live mode  | Companion WhatsApp linked-device agent, talking outbound over HTTPS    |
| Design     | Custom glass UI, light/dark/system theme, reduced-motion support       |

## License

MIT — see [LICENSE](LICENSE).
