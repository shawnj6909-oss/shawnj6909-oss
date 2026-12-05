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

## Gemba — voice-powered AI facilitation for process improvement workshops

Map any business process in under 30 minutes — no consultants, no sticky notes, no wasted meetings.

![Gemba — Kaizen Workshop in session](gemba-workshop.jpg)

Most SMBs know their operations are broken; they just can't afford to fix them. A traditional process consultant costs $5,000–$15,000 per engagement, and a Lean Six Sigma expert takes weeks to map a workflow. Gemba is an AI facilitator that conducts a structured discovery session with your team — live, via voice — and produces a complete swimlane process map automatically. You speak; it listens, probes, and guides. The whole session takes 20–30 minutes, and the output is production-ready.

**Why it's a multiplier for SMB automation:** you cannot automate a process you don't understand, and most SMBs can't tell you their process — it only exists in someone's head. The traditional path (discovery meeting, a week of documentation, two rounds of review) takes 3–4 weeks before a line of code is written. Gemba compresses discovery into a single session, so automation engagements can be scoped and priced the same day. You walk out with every step documented, every role identified, every tool named, and every handoff and bottleneck flagged.

**The seven critical questions:** every session is built around the seven questions a Lean expert would ask, in order — what triggers the process; the step-by-step walkthrough; who does each step and with what tool; where the handoffs are; where things slow down or get stuck; where errors and rework happen; and the one thing you'd fix tomorrow. The facilitator covers all seven in depth, without letting the client skip ahead or give vague answers.

**Key features:**

- **Voice-native facilitation** — the AI joins via microphone, meeting audio capture (Google Meet, Zoom, Teams), or direct dial-in via Twilio. Natural, short sentences — it sounds like a senior consultant, not a script.
- **Seven-stage guided slideshow** — a structured deck tracks the conversation in real time, each stage mapping to one or more of the seven questions.
- **Progressive process card & swimlane generation** — a process card builds incrementally on screen during the session, then crystallizes into a complete swimlane diagram: every stakeholder in their own lane, every step, handoff, decision point, and pain point, with estimated time per step. Reviewable, regeneratable with feedback, and printable.
- **Document upload & analysis** — drop in PDFs, Word, Excel, or images before or during the session; Gemba reconstructs the current process from the materials, so the facilitator has full context before a word is spoken.
- **Live transcript with role separation** — every word captured and separated by speaker (Facilitator, You, system events), downloadable at any time.

**Who it's for:** automation consultants running discovery in 30 minutes instead of 3 weeks; operations managers documenting processes without a consultant; no-code builders who need the blueprint before building in Make, Zapier, or n8n; fractional COOs standardizing discovery across clients; SMB owners finding the one bottleneck worth fixing first.

**Tech stack:** React + TypeScript + Vite · Tailwind CSS v4 · OpenAI Realtime API (WebRTC) for voice · GPT-4o for AI facilitation · Google Gemini for process-map generation · GPT-4o mini for document analysis · Framer Motion · Twilio Programmable Voice for dial-in.

---

## Other work

- **[Ownly](https://github.com/shawnj6909-oss/ownly-network-website)** — website built with React + TypeScript + Vite + Tailwind.
