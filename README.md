# Margio: quotes for contractors that keep their margin

[![Live demo](https://img.shields.io/badge/Live%20demo-margio.pl-6D5BF0?style=for-the-badge)](https://margio.pl) ![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript_strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17_+_pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)

**A B2B SaaS for electrical and construction contractors. It reads a cost estimate, matches every line to products in wholesaler price lists, builds a quote for the client and warns when supplier price changes eat the margin.** It is in production at [margio.pl](https://margio.pl) and is the subject of my engineering thesis.

[Code samples](docs/CODE.md) · [Architecture](ARCHITECTURE.md) · [Try the demo](#try-it)

![Project items: matched products, quantities, cheapest offers](docs/screenshots/project-items.png)

## The problem

A contractor bidding for a job gets a cost estimate with lines like *"Przewód YDYp 3x2,5 układany pod tynkiem"*. To price it, someone has to find each line in several wholesaler price lists, by hand, in Excel. Every supplier names the same cable differently, sells it per 100 m drum instead of per metre and changes prices every month. One line priced against the wrong product, or the wrong unit, quietly takes money out of the job.

Margio does that matching, shows how sure it is about every line, lets the user fix the uncertain ones in a few clicks and remembers the fixes for next time.

## Try it

Open [margio.pl](https://margio.pl/login) and log in with `demo@margio.app` / `demodemo`. A short guide walks through three prepared projects: a new estimate, one in progress and an approved quote where wholesale prices went up.

Every demo login gets a **private copy** of the demo company that is deleted after 24 hours, so you can change, approve and delete anything without affecting other visitors.

## How it fits together

```mermaid
flowchart LR
    U["Browser<br/>Next.js App Router, React 19"] --> API["API routes<br/>JWT session, tenant from token"]
    API --> P["Matching pipeline<br/>decideMatch()"]
    API --> DB[("PostgreSQL 17 on Supabase<br/>pgvector, pg_trgm")]
    P --> DB
    P --> E["OpenAI embeddings<br/>catalog and estimate lines"]
    P --> L["gpt-4.1-mini<br/>picks among 5 candidates, never sees prices"]
    API --> X["Exports<br/>PDF for the client, Excel orders per supplier"]
    C["Vercel cron, 03:00 UTC"] --> S["Price list sync<br/>from supplier links"] --> DB
```

Every estimate line goes through layers ordered from cheap and certain to expensive and fuzzy:

| Layer | What it does | Uses AI |
|---|---|---|
| 0. Normalization | parses CSV and XLSX, Polish number formats, units, synonyms (`kabel` = `przewód`) | no |
| 1. Exact match | EAN, then SKU, then the company's own dictionary, then the normalized name | no |
| 2. Parameters | drops candidates whose cross-section, rating, IP class, power or colour contradict the line | no |
| 3. Semantic search | pgvector similarity over OpenAI embeddings of the catalog | embeddings |
| 4. LLM rerank | the model chooses one of 5 candidates or answers "none of these" | yes |
| Unit gate | an automatic match whose units cannot be converted goes to a person | no |
| 5. Human review | the user decides; the decision feeds the company dictionary | no |

After matching, Margio looks for the same product in the other price lists (by EAN or name) and offers the cheapest one.

## In numbers

*As of 25 December 2026.*

| | |
|---|---|
| **~23,400 lines** | of TypeScript, plus 18 versioned SQL migrations, 83 commits since May 2026 |
| **44 API routes, 10 screens** | all with Polish UI, English code and English API errors |
| **227 automated tests** | run without a database or network; database checks run in transactions that are always rolled back |
| **100+ SQL queries** | each one checked by a test for a `tenant_id` filter |
| **0 wrong automatic matches** | with the LLM layer on the 39-line control set, down from 3; matches accepted without a person went from 7 to 22 |
| **$0.0087** | model cost of the whole 39-line run (26 LLM calls) |

## Measured, including where it fails

The LLM layer only went to production after it was measured with the same function the app uses. Two data sets, two very different results:

| | Control set: 39 lines, demo catalog | Real data: 176 tender lines, 12,303 products |
|---|---|---|
| Right product as first choice, without / with LLM | 86% → **100%** | 9% → 14% |
| Matched automatically, without / with LLM | 7 → **22**, all correct | 0 → 7, of which 4 wrong |
| Recognised "this product is not in the catalog" | n/a | 14% → 27% |
| Time per line, mean | 354 → 1199 ms | 485 → 942 ms |

The real-data run uses public tender bills of quantities and public manufacturer price lists (Ospel, Kopos, Elektro-Plast). It showed a weakness the control set hid: those catalogs contain hundreds of nearly identical sockets and switches, and the embeddings barely separate "single" from "double". The right product was among the 5 candidates for only 4 of the 18 catalog lines the LLM saw, so the LLM could not pick it. That is a retrieval problem, not a model problem, and it is the next thing to fix. An attempt to search by the product description alone was tried and withdrawn because it did not help.

## What broke and how it was fixed

**The vector search was confidently wrong.** In the first measurement, every wrong automatic match came from semantic similarity ≥ 0.9, which skipped the LLM. Now the LLM confirms those as well, and if it does not answer, the line goes to a person instead of being accepted ([code](docs/CODE.md#high-similarity-matches-are-confirmed-never-trusted-blindly)).

**The model bought labour.** On real estimates it auto-accepted "connecting wires to terminals" as a connector and a "cable line test" as a cable. The prompt now has an explicit rule for work-only lines, and those errors went from 2 to 0 ([code](docs/CODE.md#rules-the-model-gets-written-from-measured-failures)).

**One wrong click could poison every future quote.** A manual decision became a dictionary rule that auto-accepted the same line forever. Now a human-made entry is trusted only when the wording is close to the product (pg_trgm similarity, calibrated on real data) or the same choice was made twice ([code](docs/CODE.md#a-dictionary-that-one-wrong-click-cannot-poison)).

**`3x2,5` became `3x25`.** Normalization dropped the decimal comma inside product names, which turns a 2.5 mm² cable into a 25 mm² one. Fixed with locale-aware parsing and a data migration that rewrote stored names and dictionary keys ([code](docs/CODE.md#numbers-the-way-polish-price-lists-write-them)).

**Visitors saw each other's changes in the demo.** One shared demo account meant anyone could approve or delete the projects the next person wanted to see. Now one SQL function clones the template company for each login, shifting all dates so the story always happens "now" ([code](docs/CODE.md#a-private-demo-copy-for-every-visitor)).

## Decisions worth asking about

- **Deterministic first, AI last.** EAN, SKU and technical parameters decide whenever they can. The LLM is a tie-breaker between candidates that already passed hard checks, not the matcher.
- **The model never sees prices.** The candidate type has a name and a unit and no price field, so it cannot leak by accident. The answer is a strict JSON schema whose choice is an enum of the shown candidates or `null` ([code](docs/CODE.md#the-model-can-only-pick-a-shown-candidate)).
- **One decision function for production and benchmarks.** `decideMatch()` only reads from the database; the API route saves its result. The evaluation scripts call the same function, so the numbers above describe the production code path.
- **No ORM, raw parameterized SQL.** Every query is visible and reviewable. A test scans all of them and fails the build on a data query without a tenant filter ([code](docs/CODE.md#a-test-that-fails-on-any-sql-query-without-a-tenant-filter)).
- **Contract price vs today's price.** An approved quote keeps the margin the contractor agreed to, while alerts compare against current prices. Mixing the two would either freeze the alerts or move an agreed quote under the user's feet.
- **Brute-force limits live in Postgres.** Serverless instances share no memory, so failed logins (per e-mail and per IP) and registrations are counted in the database and checked before bcrypt runs. The API answers 429 with `Retry-After`.
- **Model choice on evidence.** `gpt-5-mini` was tested against `gpt-4.1-mini`: no more accurate, about 2.5× the cost, several times slower and with timeouts, so it was not adopted.

## What it looks like

| | |
|---|---|
| ![Projects with progress](docs/screenshots/projects.png) | ![Quote with global margin](docs/screenshots/quote.png) |
| *Projects at different stages* | *Quote: one margin for all lines, totals for the client* |
| ![Approved quote with price alerts](docs/screenshots/approved-quote-alerts.png) | ![Price lists from file and from a link](docs/screenshots/price-lists.png) |
| *Approved quote: wholesale prices went up, lines below the threshold* | *Price lists from a file or a supplier link, synced every night* |
| ![Guided tour](docs/screenshots/onboarding.png) | ![Dark mode](docs/screenshots/dark-mode.png) |
| *A short guide on the real screens* | *Dark mode* |
| ![Settings and company dictionary](docs/screenshots/settings.png) | ![PDF quote for the client](docs/screenshots/investor-pdf.png) |
| *Settings: margin or markup, alert threshold, company dictionary* | *PDF quote for the client, in Polish* |

<p align="center"><img src="docs/screenshots/mobile.png" width="260" alt="Project items on a phone"><br><em>Works on a phone, too</em></p>

## Tech stack

| Area | Technologies |
|---|---|
| Frontend | **Next.js 16** (App Router), **React 19**, **TypeScript** (strict, no `any`), **Tailwind CSS 4**, light and dark theme, responsive |
| Backend | Next.js route handlers, **node-postgres** with raw parameterized SQL, nightly price list sync on Vercel cron |
| Database | **PostgreSQL 17** on Supabase, **pgvector** (semantic search), **pg_trgm** (fuzzy matching, dictionary trust), PL/pgSQL functions, 18 idempotent migrations |
| AI | **OpenAI** embeddings, **gpt-4.1-mini** with strict structured output, evaluation harness with dry-run, model comparison and threshold sweep |
| Auth and security | custom **JWT** + **bcrypt**, multi-tenant isolation, rate limiting in Postgres, SSRF-safe URL import, Supabase public API roles revoked with default-deny RLS |
| Files | `papaparse` and `xlsx` (import, automatic column mapping), `exceljs` (orders per supplier), `@react-pdf/renderer` (client quote) |
| Testing and quality | **Vitest** (227 tests), ESLint with 0 warnings, `tsc` strict, database checks in rolled-back transactions |
| Deploy | **Vercel** (Frankfurt region), Supabase, custom domain |

## Limits and what's next

- **Retrieval on large manufacturer catalogs** is the weak spot (see above). Next: hybrid search (vectors plus trigram and parameters) and a mode where the LLM only suggests and never accepts on such data.
- **LLM confidence is not calibrated.** Raising the threshold to 95 on real data still let 2 of 3 automatic matches through wrong, so the threshold is not a safety mechanism on its own.
- **Billing** (Stripe) and enforcing the PRO and TEAM plans are not finished.
- **The control set was written by the same person as the rules**, so it is not fully independent. The real-data set exists because of that.

## My role

I designed and built Margio on my own: the product idea, the matching pipeline, the database schema, the measurements and the deployment. The decisions above are mine, and so are the trade-offs. I built it with Claude Code, which wrote much of the code to my specifications, reviewed by me and checked by tests and measurements.

The full source is private. I am glad to walk through it live.

**Bartłomiej Dobranowski**, Computer Science student · [GitHub](https://github.com/xtfee) · [LinkedIn](https://www.linkedin.com/in/bartlomiej-dobranowski/) · ecomdobranowski@gmail.com
