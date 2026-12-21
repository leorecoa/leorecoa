<div align="center">

# Leandro Jessé

**Full Stack Developer building product-driven applications with React, TypeScript, FastAPI, PostgreSQL and Supabase.**

I build practical software products with structured architecture, secure data access, tested business rules and production-oriented delivery.

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=111827" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=111827" alt="Supabase" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

</div>

---

## Featured product

### Job e Comissões — multi-tenant SaaS for barbershops

**Live product:** [www.jobecomissoes.com.br](https://www.jobecomissoes.com.br) · **Repository:** [leorecoa/Job-e-Comiss-es](https://github.com/leorecoa/Job-e-Comiss-es)

A production SaaS that runs the daily operation of barbershops: public online booking, agenda, services, professionals, sales, commissions and monthly financial closing — built from a real barbershop workflow and now in a controlled pilot.

**What it proves in production**

- **Multi-tenancy with database-level isolation** — every record is scoped by `barbershop_id`, enforced by PostgreSQL Row Level Security, with owner, barber and Super Admin roles.
- **Financial integrity** — commissions calculated per professional, advances (vales) persisted and deducted from the balance, monthly closing as a review step, and effective commission payments recorded separately with amount, date, method, responsible user, partial payments and reversals that preserve history.
- **Subscription billing** — Essencial and Equipe plans with a 14-day trial and grace period, integrated with Asaas; the full subscribe, pay and cancel cycle was validated in sandbox, including webhook processing with a real provider event. Production charging is being activated.
- **Protected public booking** — Cloudflare Turnstile, honeypot and phone validation on the public `/book` flow.
- **Operations** — custom domain, transactional email through Resend, Sentry error monitoring with direct fixes, support panel and an assisted WhatsApp message queue.
- **Delivery discipline** — small pull requests, merge only on fully green CI (unit, integration and Playwright critical flows), main-branch checks verified after every merge, documentation updated in the same pull request.

**Stack:** React 19, TypeScript, Vite, Tailwind CSS, Supabase (Auth, PostgreSQL, RLS, Storage), Vercel, Sentry, Resend, Asaas, Vitest, Playwright, GitHub Actions.

---

## Other projects

### RagResover — local-first RAG platform

Retrieval-Augmented Generation platform for private documents: ingestion of PDF, DOCX, TXT, Markdown and JSON, chunking, embeddings, PostgreSQL with pgvector, semantic search and answers with cited sources. FastAPI backend, React interface, Docker Compose, Alembic migrations and automated backend tests.

**Repository:** [leorecoa/RagResover](https://github.com/leorecoa/RagResover)

### Mansão Maromba — e-commerce application

Full stack store with product discovery, persistent cart, protected checkout, order processing with stock control, Google OAuth, role-based administration and Supabase Row Level Security. React 19, TypeScript, Zustand, TanStack Query, Vitest and Playwright.

**Repository:** [leorecoa/Projeto-Site-Mansao-Maromba](https://github.com/leorecoa/Projeto-Site-Mansao-Maromba)

---

## GitHub achievements

- **Pull Shark x3** — 128+ merged pull requests, earned through the continuous delivery of Job e Comissões.
- **Quickdraw** — fast issue and pull request resolution.

## Engineering focus

- Multi-tenant SaaS and operational management systems
- Financial rules modeled before the interface, with auditable history
- Secure Supabase applications with Row Level Security
- API development with FastAPI
- Automated tests, CI and production validation

## Contact

- **Product:** [www.jobecomissoes.com.br](https://www.jobecomissoes.com.br)
- **GitHub:** [github.com/leorecoa](https://github.com/leorecoa)
- **LinkedIn:** [linkedin.com/in/leandro-jessé-7b575539a](https://www.linkedin.com/in/leandro-jess%C3%A9-7b575539a/)
- **TikTok (development):** [@recoadevfullstack](https://www.tiktok.com/@recoadevfullstack)
