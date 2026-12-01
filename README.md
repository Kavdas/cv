# Nurdaulet Sadvakas — CV

**System Administrator · Backend & AI Developer · Product Tech Lead** — Astana, Kazakhstan

> I keep infrastructure running, build the AI assistants that run on top of it — and
> own one product technically end to end.

### 🔗 Two pages, one source of facts

- **What is running — the project page:** https://kavdas.github.io/cv/
  Screen-by-screen: every service I run, with the evidence — screenshots, real code,
  architecture diagrams and three demos you can play with (borrower scoring, knowledge-base
  retrieval, the log anomaly detector).
- **The CV document:** https://kavdas.github.io/cv/cv.html — the same career as a printable
  document, bilingual (`?lang=en` / `?lang=ru`).
- PDF: [English](Nurdaulet_Sadvakas_CV_EN.pdf) · [Русский](Nurdaulet_Sadvakas_CV_RU.pdf),
  generated from `cv.html` with headless Chrome.

Both pages are self-contained HTML — no build step, no dependencies, no framework. The only
assets are the screenshots in `media/`.

---

## What I do

System administrator with current, hands-on responsibility for Windows and Linux
infrastructure, Active Directory and Group Policy, network equipment, and the Bitrix24
CRM / internal business systems a sales team runs on — backed by a formal foundation in
cybersecurity and backend development. In parallel I ship production AI assistants
(retrieval-augmented generation over a Markdown knowledge base, Voyage AI embeddings,
the Claude API, Telegram bots on aiogram) and lead AIPATER technically: an outsourced MVP
I audited and now release, with v2 being built on Go, Flutter and PostgreSQL.

**Three tracks, run together:**

| Systems & infrastructure | Applied AI & backend | Product & delivery |
|---|---|---|
| Windows Server / Linux administration | RAG: chunking, embeddings, similarity search | Technical ownership of AIPATER |
| Active Directory, Group Policy (GPO) | Claude API synthesis, prompting, cost budgets | Releases to App Store / TestFlight, Google Play |
| Network equipment, TCP/IP, monitoring | Telegram bots on aiogram 3, FastAPI services | Requirements, specs, vendor acceptance |
| Backup & recovery verification | Go services, PostgreSQL schema design, Docker | ADRs and technical documentation |
| Bitrix24 CRM & internal business systems | | |

## Experience

- **AIPATER** — Technical Lead / Product Owner · *Nov 2026 – present*
  Property buy-out and installment service (mobile app, staff CRM, one API). Audited the
  outsourced MVP into a prioritized list of release blockers; run Railway deployment and the
  store release paths; designing and building v2 — Go API over PostgreSQL, Flutter client,
  Next.js CRM — with scoring and finance ported under a parity rule against fixtures taken
  off the live MVP (141 scoring / 257 finance cases).
- **Melody House LLP (BIART)** — System Administrator · Internal Systems & Automation · *Jul 2026 – present*
  Windows Server / Linux infrastructure, Active Directory & GPO, network equipment, backup
  and recovery verification. Built the company's CRM in Bitrix24 from scratch — pipelines,
  deal cards, stage rules and payment automation, so a payment landing on a weekend is
  recorded by itself. Run contracts with counterparties and payment requests end to end.
  Designed «Учётка», the school's accounting system built by an external vendor: teacher
  payroll, class scheduling, accounting flows, and subscriptions tied to Bitrix24 deals so
  each one carries the responsible manager; ran requirements, the 29-page specification and
  acceptance. Built and run the BIart Support Bot; building the school's WordPress site;
  documented the sales and operations processes end to end.
- **BI Education** — Full-stack Developer, Internship (AITANYM project) · *Mar – Aug 2026*
  Frontend & backend for an educational video platform; Python / Manim video pipeline; QA;
  outreach to partner schools. *Strong written reference available.*
- **Qazaq Cyber Sport Federation** — Frontend Developer, Internship · *2024 & 2025*
  Maintained and modernized the federation's WordPress site — theme templates, custom
  CSS / JS, PHP, responsiveness, redesign.

## Selected projects

### AIPATER — property buy-out and installment service
`Go` · `Flutter` · `PostgreSQL` · `Node.js` · `React` · `MongoDB` · `Railway` · `Docker`
Client app, staff CRM and a single API. Deterministic borrower scoring (six weighted factors
→ 0–100 score, A–E class, stop-flags, comfortable / maximum payment) — deliberately not an LLM.
v2 API in Go over a normalized PostgreSQL schema, ported against MVP fixtures so no migrated
client's score can move by a point. AES-256-GCM document encryption, scrypt passwords,
session tokens stored only as hashes. *(Private — commercial product.)*

### BIart Support Bot — internal employee-support assistant on Telegram
Answers staff questions about Bitrix24 and the internal accounting system from a knowledge
base, and hands off to a live operator when it can't. *(Private repository — internal tool.)*
`Python` · `aiogram 3` · `SQLite` · `Voyage AI embeddings` · `Claude API` · `numpy` · `pytest`
- RAG over a Markdown knowledge base: chunking, embeddings, cosine similarity in numpy —
  one SQLite file, no Postgres, no vector database, nothing to operate
- Graded modes: relay-only → quote mode → full Claude answers
- Access by approval, roles (employee / operator / admin), operator case workflow
- Daily token and call budgets with graceful degradation; runs unattended under systemd

### Sift — self-hosted log triage
**Code: [github.com/Kavdas/sift](https://github.com/Kavdas/sift)**
`Python` · `FastAPI` · `SQLAlchemy (async)` · `SQLite` · `Claude API` · `pytest` · `CI/CD`
Mines templates out of raw logs (online Drain algorithm), catches what's statistically
unusual with four independent detectors, correlates findings into incidents, and writes the
on-call brief — via 16 heuristic playbooks or an LLM, with log content always treated as
untrusted input. Desktop mode with a tray icon; 267 tests, ruff + mypy clean, CI on GitHub
Actions. Also watches this portfolio's own production service, the BIart Support Bot.

### svidanie-astana — booking site for date nights
**Code: [github.com/Kavdas/svidanie-astana](https://github.com/Kavdas/svidanie-astana)**
`NestJS` · `TypeScript` · `Supabase (PostgreSQL)` · `Vercel` · `Railway`
Real-time slot availability accounting for package duration and room reset, 50% prepayment
via Kaspi, a two-role admin panel with a manager workspace for phone bookings, permissions
enforced in the database with Row Level Security, Telegram notifications.

### Second Brain — Telegram bot over an Obsidian vault
`Python (stdlib)` · `Telegram Bot API` · `faster-whisper` · `Google Calendar API` · `systemd`
Files links, thoughts, photos and voice notes into the right folder of a Markdown knowledge
base — sources, concepts, entities, project journals, dated tasks. Voice transcribed locally,
nothing leaves the machine. Editing the Telegram message edits what the bot already wrote.

### Softly — personal finance tracker *(technical showcase)*
`Go` · `PostgreSQL` · `PWA` · `Docker` · `IMAP`
Turns bank notifications and statements (Kaspi, Freedom, Halyk…) into categorized analytics.
Free-text notification parser (RU / KZ / translit / EN), statement import (CSV / XLSX / PDF)
with deduplication, a rules engine with 20+ categories, month-end forecasting, offline PWA.

### BIart — school website
**Live demo: [kavdas.github.io/biart-mono](https://kavdas.github.io/biart-mono/)** · [Kazakh](https://kavdas.github.io/biart-mono/kz/)
`WordPress` · `PHP` · `JavaScript` · `Python` · `Docker (wp-env)`
Custom WordPress block theme built from the school's brand book in two languages (RU / KZ),
native blocks only — the school edits every text, price and photo in the admin itself. Direction
tabs read from the real schedule; a second page rents out the 636 m² Music Hall with a video
background and a 26-photo gallery; a Python pipeline rebuilds every photo into WebP 480–2000 px
with `sizes` matched to the CSS crop. Security hardening (CSP, locked headers, XML-RPC disabled)
and SEO (JSON-LD, Open Graph, hreflang).

### AITANYM — educational video pipeline (BI Education)
`Python` · `Manim` · `REST APIs` · `SQL`
Python / Manim scripts rendering lesson videos for Kazakhstani schools; a streamlined
production workflow adopted across the team; QA of the delivery website.

### QCSF — official website
`WordPress` · `PHP` · `HTML` · `CSS` · `JavaScript`
Two internships (2024–2025) maintaining and modernizing the federation's WordPress site —
theme templates, custom CSS / JS, PHP, responsiveness, redesign.

## Skills

`Windows Server` `Active Directory` `Group Policy` `Linux` `TCP/IP` `Networking`
`Backup & recovery` `Monitoring & logging` · `Bitrix24` `CRM administration`
`Requirements & specifications` `Vendor management & acceptance` `Process documentation` ·
`Python` `Go` `FastAPI` `Flask` `REST API` `RAG` `Embeddings (Voyage AI)` `Claude API`
`aiogram 3` `Node.js` `NestJS` · `PostgreSQL` `SQLite` `MongoDB` `SQLAlchemy (async)`
`Alembic` `Row Level Security` · `HTML` `CSS` `JavaScript` `TypeScript` `Flutter (Dart)`
`WordPress` `PHP` `PWA` · `Docker` `Docker Compose` `Git` `systemd` `Railway` `pytest`
`CI/CD (GitHub Actions)` · `Network security` `Malware analysis` `Threat detection`
`Secure programming`

**Education:** B.Sc. Cybersecurity — Astana IT University (2022–2025)
**Languages:** English B2 · Russian native · Kazakh native

## Contact

- Email: nurdaulet.sadvakas@gmail.com
- GitHub: [github.com/Kavdas](https://github.com/Kavdas)
- LinkedIn: [linkedin.com/in/nurdaulet-sadvakas](https://www.linkedin.com/in/nurdaulet-sadvakas-21a6902b0/)

---

<sub>RU: интерактивное резюме с переключением EN/RU — https://kavdas.github.io/cv/ · PDF-версии в этом репозитории.</sub>
