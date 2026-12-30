# Ismail Iusifli

**Backend engineer | TypeScript, Python, PostgreSQL.** I build the parts of a product that are expensive to get wrong: billing, payment webhooks, auth and integrations. Then I run them in production.

- **Sole engineer** of the platform behind an online school with **300+ active students a month**: site, CRM, LMS and payments, live since March 2026.
- **External client, 2026:** a CRM + LMS now used by **25 staff across 3 branches** to manage 200+ students.
- **Available now** for a long-term remote contract (US or EU hours), ideally on backend or product engineering at an early-stage startup.

📧 ismail.yusifli86@gmail.com · [LinkedIn](https://www.linkedin.com/in/ismail-iusifli) · [Portfolio](https://yusifli-portfolio.vercel.app)

---

## How I build: decisions from a production system

The school platform's code is private. These are the decisions I'm happy to walk through line by line on a call.

| Problem | What I did |
|---|---|
| Two staff members marking the same lesson at the same moment must never charge a student twice | Debits lock the student row inside a transaction, so a conflicting write waits or is rejected, never applied twice. A review showed `SERIALIZABLE` + `FOR UPDATE` was aborting most concurrent writes, so I redesigned it around an explicit, deadlock-free lock order: see edtech-billing-core below |
| A payment webhook can be forged, replayed or delivered twice | Timing-safe token check and the provider's IP allowlist; a unique idempotency key turns a duplicate delivery into a no-op (`P2002`); the payment is re-fetched from the provider's API before any balance changes |
| Login timing can reveal which emails have accounts | Unknown emails still run a bcrypt compare against a dummy hash, so both paths cost the same; login rate limits live in Postgres and survive restarts |
| Paid lessons must not leak through shared links | Lesson content is served only after a per-request enrollment check; storage access goes through short-lived presigned URLs |
| Money rules break silently, not loudly | ~1,500 test cases across 194 test files, plus a 24-check suite that runs the real billing, payment, payroll and lead-conversion code against a live database and asserts the financial invariants |

**Scale of that codebase:** ~80K lines of TypeScript and Python, 43 data models, 28 migrations, three apps (landing, CRM, LMS) behind one edge proxy with cross-subdomain SSO.

---

## Public projects

### [edtech-billing-core](https://github.com/alt-f6/edtech-billing-core) | Billing engine for education platforms
The school platform's money logic extracted into a standalone library: an **append-only ledger** enforced by a database trigger, a deadlock-free lock order for concurrent attendance marking, and a payment webhook that re-verifies every payment with the provider. **104 integration tests** against real PostgreSQL, including deterministic concurrency interleavings and randomized ledger invariants that caught a real double-refund bug.

`TypeScript` `PostgreSQL` `node-postgres` `Vitest` `GitHub Actions`

### [pg-interleave](https://github.com/alt-f6/pg-interleave) | Deterministic PostgreSQL concurrency testing
A **Rust PostgreSQL wire-protocol proxy** with a published **TypeScript SDK**. It can pause SQL statements at exact boundaries, inject deadlocks (`40P01`), or drop a connection **after a real commit** to test ambiguous outcomes and unsafe retries. Includes seeded schedule fuzzing, trace record/replay and `assertFired()` checks so a test can't silently pass without injecting the intended fault. CI covers PostgreSQL 14–16.

`Rust` `TypeScript` `PostgreSQL` `Concurrency Testing` `npm`

### [Euclidn't](https://github.com/alt-f6/euclidnt) | A black hole in your terminal
A first-person puzzle game I started for fun. Five worlds connected by seamless portals, puzzles you solve with your past selves, and a black hole that bends light. Every frame is ray marched on the CPU and printed as colored text. One dependency (`libc`), 60 FPS in a 200×55 terminal on my laptop, and **41 tests**, including bots that solve both puzzle rooms using only the in-game hints.

`Rust` `Computer Graphics` `Ray Marching` `Multithreading`

### [cleanroom](https://github.com/alt-f6/cleanroom) | An AI trading agent that survives prompt injection
Most defenses try to *detect* malicious text. cleanroom makes a successful injection useless instead: the only LLM in the pipeline has **no tools**, and the decision to trade or veto is **deterministic code** checking validated fields against market data. In the project's own benchmark, **0 of 15** hardened injection attacks produced an order, with 53 passing tests. Built for the Alpaca × lablab.ai AI Trading Agents hackathon.

`Python` `FastAPI` `Gemini` `Next.js`

### [luxury-beauty-booking](https://github.com/alt-f6/luxury-beauty-booking) | Live booking funnel for a hair studio
Three-step mobile booking flow in Azerbaijani and Russian: the client lands in a prefilled WhatsApp chat, the studio gets an instant Telegram notification.

`Next.js 16` `React 19` `TypeScript` `Tailwind v4`

---

## Stack

- **Languages:** TypeScript, Python, Rust
- **Backend:** Node.js, Next.js, FastAPI, AsyncIO, REST, webhooks
- **Data:** PostgreSQL (isolation levels, row locks, indexing), Prisma, S3-compatible storage
- **Infrastructure:** Docker, Ubuntu VPS, Caddy, systemd, Git, GitHub Actions
- **Testing:** Vitest, pytest, `cargo test`

English C1 · Russian native · Azerbaijani conversational · Telegram [@flames_8](https://t.me/flames_8) · Off the clock: competitive ice hockey
