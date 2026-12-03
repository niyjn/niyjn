<h1> Howdy, im niyjn. </h1>

**Gabriel** — Back-end, Data Engineering & Applied AI Developer

### 📬 Find me at
[![Github Badge](https://img.shields.io/badge/-Github-black?style=flat-square&logo=github)](https://github.com/niyjn)
[![Linkedin Badge](https://img.shields.io/badge/-LinkedIn-blue?style=flat-square&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/gabriel-schafranski-15434a350/)
[![Email Badge](https://img.shields.io/badge/-Email-6D4AFF?style=flat-square&logo=protonmail&logoColor=white)](mailto:gabschhf@proton.me)
[![Discord Badge](https://img.shields.io/badge/-Discord-5865F2?style=flat-square&logo=Discord&logoColor=white)](https://discord.com/users/734963933068132362)

### About me... <img src="https://media.giphy.com/media/VgCDAzcKvsR6OM0uWg/giphy.gif" width="50">
I'm a **Software Engineering undergraduate [@ Campo Real University Center](https://guarapuava.camporeal.edu.br/)** working in production with **Back-end, Data Engineering, and Applied AI**. I love turning messy operational problems into reliable, observable software.

## Summary <img src="https://media.giphy.com/media/WUlplcMpOCEmTGBtBW/giphy.gif" width="30">

- I build and maintain **production back-end services, ETL/data pipelines, and LLM workflows** in Python, Java (Spring Boot), and Node.js.
- Focused on **clean/hexagonal architecture, idempotency, transactional outbox, PostgreSQL, Docker, automated testing, and structured observability**.
- Most of my work live in private work repositories, below is an architectural overview of what I ship in production alongside my public reference projects.

## Tools and Technologies I use
<p align="left">
  <img src="https://skillicons.dev/icons?i=py,java,spring,nodejs,ts,js,fastapi,flask,express,react,postgres,redis,sqlite,docker,aws,cloudflare,githubactions,git,postman" />
</p>

## Featured Work (Public)

| Project | Highlights | Stack | Repo |
| :--- | :--- | :--- | :--- |
| **licita-demo** | Public procurement (PNCP) pipeline with PDF/OCR participant extraction, CNPJ root reconciliation, and an auditable data-quality funnel. | Python, Flask, PostgreSQL, Docker, OCR, AWS (ECS/S3/RDS) | [📂 Code](https://github.com/niyjn/licita-demo) |
| **energia-real** | End-to-end Data Warehouse (9 power plants): CCEE/Open-Meteo extraction, 48-rule Data Quality engine (caught a R$ 165.7M / 20.6% revenue distortion), Star Schema + SCD2, and Power BI (DAX) auditing 3.12 TWh. | Python, SQL, PostgreSQL, Playwright, pandas, Power BI | [📂 Code](https://github.com/niyjn/energia-real) |

## 🏗️ Production Systems (Private Repos)

| System | Engineering Highlights | Stack |
| :--- | :--- | :--- |
| **IDP & Multi-Provider LLM Worker** | Refactored to **hexagonal architecture**; unpacks nested archives & AES-encrypted PDFs with OCR fallback, provider-neutral LLM layer (Structured Outputs / JSON Schema, caching, cost ledger), hybrid search (`bge-m3` embeddings + BM25), transactional outbox (email/Slack), and offline replay/failure tests. | Python, Starlette, PostgreSQL, Pytest, Loguru, GitHub Actions, Railway |
| **Distributed Public Data ETL** | Durable **lease-based concurrent queue in PostgreSQL** with global concurrency caps and crash recovery, multi-tenant batch ingestion (PNCP, TCE-SP/AUDESP, Receita Federal), rate-limit-aware retries, and canonical outbox publishing. | Python, FastAPI, PostgreSQL, Docker, GitHub Actions |
| **Multi-Tenant Commercial Intelligence API** | Migrated to **multi-tenancy** with tenant-scoped auth/workers, versioned rule engine with shadow mode, idempotent ingestion, concurrency-safe CRM delivery (Bitrix24), and integration/property-based testing (**Testcontainers, WireMock, jqwik**). | Java, Spring Boot, Spring Security, PostgreSQL, Flyway, React, TypeScript |
| **Queue-Driven B2B Outreach Orchestrator** | Multi-channel state-machine workflow (WhatsApp + email) with Redis idempotency, transactional outbox for verified CRM stage transitions, signed webhooks, and LLM reply classification (**>3x outreach throughput**). | Node.js, Express, Redis, BullMQ, PostgreSQL, SendGrid, Twilio |
| **Real-Time Passive Monitor** | Distributed passive capture with resilient local queue, Chrome Extension (Manifest V3) control panel, and backend heartbeat watchdog with real-time Slack alerts. | Node.js, Python, SQLite, Playwright, Manifest V3 |
