<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:30363d&height=150&text=Gustavo%20Henrick&fontColor=e6edf3&fontSize=42&fontAlignY=40&desc=Software%20Engineer%20%C2%B7%20POS,%20retail%20%26amp%3B%20payments&descSize=17&descAlignY=68" width="100%" alt="Gustavo Henrick — Software Engineer · POS, retail & payments">

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/gustavo-henrick-dev20/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge)](mailto:guuga.dev20@gmail.com)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fgtsofthub.com.br&up_message=live&down_message=down&label=gtsofthub.com.br&style=for-the-badge)](https://gtsofthub.com.br)

<sub>São Paulo, Brazil (UTC−3) · B.Sc. Computer Science student (6th semester)</sub>

<br>

[![Tech stack](https://skillicons.dev/icons?i=ts,nodejs,nestjs,angular,react,nextjs,postgres,redis,docker,nginx,ubuntu,githubactions,jest,py&perline=7)](https://skillicons.dev)

<sub>TypeScript & Node.js (NestJS) · Angular · React/Next.js · PostgreSQL (RLS, migrations) · Redis<br>Docker & Nginx on Ubuntu · GitHub Actions · Jest (unit + integration against real Postgres) · Python</sub>

</div>

<br>

I build and operate the software that runs at the point of sale. By day I work on the POS migration of a large retail chain — from legacy software to cloud-native microservices (Node.js/TypeScript + Angular), writing code in the sale flow itself and the test automation that keeps changes to it safe. On my own time I design, build and run a multi-tenant commerce SaaS, end to end, alone.

---

### What I do at work

- POS migration for a large retail chain: legacy → cloud-native microservices (Node.js/TypeScript, Angular).
- Hands-on in the **sale flow** — the code path where a failure means a store can't sell.
- Heavy **test automation** for POS: the kind of coverage that lets you change payment-adjacent code without fear.

---

### What I build on my own — [GTSoftHub](https://gtsofthub.com.br)

A multi-tenant commerce platform for small retailers, running in production for a real store: point of sale, inventory, and a WhatsApp sales bot with LLM assistance. I own every layer:

| Layer | The engineering |
|---|---|
| **Backend** | NestJS + TypeORM + PostgreSQL with **row-level security per tenant** — isolation enforced in the database, not just in the app. Redis for cache, locks and token revocation. |
| **Payments** | PIX checkout, webhook signature verification, fail-closed handling of every money state transition. |
| **WhatsApp bot** | A state-machine-driven sales funnel with an LLM layer that is **never allowed to originate business facts**: prices and totals are verified against the source of truth before anything reaches the customer. |
| **Inventory** | Append-only stock ledger with database-enforced idempotency; `current_stock` must always equal the sum of the ledger, and tests prove it. |
| **Operations** | A VPS run like it matters: versioned deploys with health-gated rollback, encrypted off-site backups with **tested restores**, watchdog + Telegram alerting, TLS auto-renewal. |
| **Security** | LGPD-first: PII masked in logs, envelope encryption for tenant secrets, JWT with server-side revocation, and adversarial security audits I run against my own API. |

> **Most of this work lives in a private repository** — the contribution graph below is what building it looks like.

---

### How I work

- **Measured, not declared** — a fix isn't done until the behavior is proven in production; "tests are green" is the start, not the end.
- **Fail-closed by default** — especially anywhere money or tenant isolation is involved.
- **Red before green** — TDD on anything that touches financial state.

---

<div align="center">
<sub>Public repos here are mostly early coursework — the production work, my employer's and my own product's, is private.</sub>
</div>
