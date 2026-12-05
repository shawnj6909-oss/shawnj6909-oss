# Hi, I'm Shawn 👋

I build AI systems that do real operational work. My main project is **Frontdesk AI** — an AI receptionist + CRM that's live in production with a real HVAC business.

---

## Frontdesk AI — AI receptionist + CRM for local service businesses

Customers book through any channel — a real toll-free phone line, inbound text, or email — and the AI qualifies the problem, quotes a deterministic price, checks real availability, and writes the record. The owner watches revenue across channels on a dashboard and runs the shop from Telegram.

**Positioning:** it replaces the $300–600/mo human answering service that only takes messages. This one books the job, across every channel.

**Status:** deployed and live on Railway (Docker, auto-deploy). A real inbound call has qualified and booked an AC repair into the production database. Live voice-line and dashboard demo available on request.

### What it demonstrates

- **One typed tool layer is the brain.** All 18 CRM operations are defined once in `src/definitions.ts` (name, description, Zod schema, handler). The MCP server, the voice agent, and the dashboard command bar all build from that array — no duplicated business logic.
- **The model never invents money or time.** `get_quote_estimate` is deterministic (integer cents) and `check_availability` returns real open slots; the LLM only chooses which tool to call. Bookings are idempotent (`idempotency_key`), so a retried call can't double-book.
- **Real-time voice as a tool-use loop.** Twilio ConversationRelay streams the call over a WebSocket into a Claude tool-use loop, with token streaming back to the caller for low latency.
- **Multi-channel booking with a unified record.** Voice, inbound SMS, and email all write into the same CRM with `booking_source` tagged. The dashboard's "Bookings by channel" panel breaks down jobs and revenue per channel in real time.
- **Correctness details that bite in production** — one timezone everywhere (slots built at shop-local wall-clock, never naive UTC), demo-safe SMS routing, a password gate on the dashboard, and a read-only boundary on the owner's AI assistant (it can look anything up but can never send, book, or cancel).

### Architecture

```mermaid
flowchart LR
  Caller["📞 Caller"] -->|toll-free| Twilio[Twilio ConversationRelay]
  Twilio <-->|WebSocket /cr| App
  SMS["💬 Text"] -->|inbound SMS| App
  Email["📧 Email"] -->|inbound email| App
  Owner["👤 Owner"] -->|web| Dash[Dashboard]
  Owner -->|chat| TG[Telegram bot]

  subgraph App["app.ts — single-port server"]
    Voice["Voice agent<br/>(Claude tool-use loop)"]
    Dash
    TG
    Brain["commands.ts<br/>command brain + read-only Q&A"]
  end

  Voice --> Tools
  Brain --> Tools
  Dash --> Tools
  Tools["definitions.ts — 18 CRM tools"] --> Store["store.ts<br/>SQLite · pricing · scheduling · timezone"]
```

A call answered live gets booked; a missed / after-hours / dropped call falls back to a texted booking link. Inbound SMS and email land in the same queue with `booking_source` tagged. Every interaction is logged to the customer timeline.

### The CRM tool layer (18 tools)

- **Read** — `find_customer`, `get_customer`, `get_quote_estimate`, `check_availability`, `list_jobs`, `list_lapsed_customers`
- **Write** — `upsert_customer`, `log_interaction`, `book_job`, `set_recurring_plan`, `reschedule_job`, `cancel_job`
- **Comms / growth** — `send_message`, `send_booking_link`, `send_booking_confirmation`, `request_review`, `record_consent`, `send_owner_digest`

The owner's AI assistant (Telegram + dashboard) is restricted to the read tools, so "who are my most valuable lapsed customers?" is answered safely, while actions like "win back lapsed customers" stay explicit and deterministic.

### Tech stack

TypeScript · Node 20 · Claude (Anthropic SDK, Haiku 4.5 for phone latency) · Twilio ConversationRelay + Programmable SMS · Model Context Protocol SDK · better-sqlite3 · Zod · ws · Telegram Bot API · Railway + Docker

---

## Other work

- **[Ownly](https://github.com/shawnj6909-oss/ownly-network-website)** — website built with React + TypeScript + Vite + Tailwind.
