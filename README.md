# Hi, I'm Mohamed Al Ganayny (Casper) 👋
 
**Pharmacist turned healthcare software builder.** I design, build and ship Arabic-first products for clinics, medical businesses and marketing teams — from the spec and data model to Docker, CI/CD and production on my own VPS.
 
I spent years inside healthcare before writing software for it: community pharmacist → pharmacy branch manager → medical sales rep → visiting-doctors program specialist (Andalusia Group) → **OPD Manager at Vascular Art Clinics**. Today I'm also co-founder of **MAJ CO. (Marketing & Joy)**, a healthcare-focused marketing agency in Cairo. That mix — clinic operations, marketing and engineering — is what I build from.
 
🔭 **Open to remote roles:** Technical Product Manager · Product Owner · AI / Automation Engineer · Full-stack Product Engineer (healthtech preferred)
 
---
 
## 🏗️ What I've built
 
> Most repos are **private** because they run live client and clinic operations. I'm happy to walk through the code, architecture and a live demo in an interview.
 
### MediShards Clinic OS — multi-tenant clinic management SaaS
Arabic-first clinic system that closes the loop from **Meta ad → lead → booking → WhatsApp confirmation → visit → invoice → purchase event back to the pixel**, so a clinic can see return on ad spend per creative.
- Modules: tenancy & plans, growth engine (leads/CRM), scheduling & front desk, EMR-lite, revenue & doctor payouts, insurance collection, inventory-lite, WhatsApp engagement hub, analytics & report builder, HR/payroll-lite, platform API & webhooks, patient portal/QR card, optional AI scribe add-on
- ~200 database tables (PostgreSQL + Drizzle), event outbox, background workers (BullMQ/Redis), PWA
- 1,100+ unit/integration test files (Vitest) + Playwright end-to-end tests, GitHub Actions CI/CD
- Self-hosted production stack: Docker Compose, Caddy, Postgres, Redis, encrypted backups
- `Next.js` `TypeScript` `PostgreSQL` `Drizzle` `Redis` `BullMQ` `Docker` `Playwright`
 
### MediShards Web — medical website engine + multi-tenant CMS
The website side of MediShards: a hub site, an Astro site engine for clinic websites, a multi-tenant CMS, a lead gateway that routes website inquiries, a site builder and an SEO desk — built as a pnpm monorepo.
- Built to migrate existing clinic sites without breaking their URLs or search rankings
- `Astro` `Payload CMS` `TypeScript` `pnpm workspaces` `Docker`
 
### MAJ Marketing Platform — the agency's operating system
Internal Arabic-first web app that gives the MAJ team one live surface for every client: Meta Ads KPIs, organic content, SEO and competitor intelligence, with AI assistance on top.
- `Next.js 16` `React 19` `Supabase (RLS)` `Vercel AI SDK` `Claude API` `Meta Graph API`
 
### Cure Pass Travels — medical tourism platform
Bilingual (EN/AR) platform for international patients: specialties, providers and quote/B2B inquiry flows, with an admin panel for the team.
- `Laravel 11` `Filament` `Spatie permissions/translatable` `Pest` `Playwright`
 
### VA Academy — medical education platform (vaacademyedu.com)
MRCS mock exams and medical courses for doctors, built on an LMS base that I extended with a full custom theme and my own features: mock-exam booking with slot locking, Geidea card payments with server-side verification, Zoom meetings, examiner marksheets, rescheduling, waitlists, reminders and SEO pages. My first production project, started before AI coding tools.
- `Laravel 11` `MySQL` `Tailwind` `Alpine.js` · deployed on Hostinger
 
---
 
## 🧰 Toolbox
 
**Languages & frameworks:** TypeScript · Python · PHP · Next.js · React · Laravel · FastAPI · Astro
**Data:** PostgreSQL · MySQL · SQL · Drizzle · Supabase · Redis
**Infra & delivery:** Docker · GitHub Actions · VPS (Hostinger, DigitalOcean) · Vercel · Cloudflare · Caddy
**Automation & AI:** n8n · Claude / OpenAI / OpenRouter APIs · AI agents & coding assistants · WhatsApp & Meta APIs
**Product:** specs & PRDs · build plans · user research with clinic staff · Google Project Management program (Coursera)
 
## ⚙️ How I work
- **Spec first.** Every product starts with a written technical spec, data model and phased build plan.
- **AI-accelerated, engineer-owned.** I learned Python, PHP, SQL, Docker and CI/CD before AI tools, and now use AI coding agents to ship faster — with tests, CI and code review keeping quality in check.
- **Domain-driven.** I design from real clinic workflows I've run myself: front desk, doctor percentages, insurance collection, patient follow-up.
- **Arabic-first.** RTL layouts, bilingual content and Egyptian/Gulf market requirements from day one.
 
---
 
💊➡️💻 *Swapping pill bottles for Python scripts — healing inefficiencies in healthcare, one line of code at a time.*
 
📫 **Let's talk:** [mohamed.a.hassan23@gmail.com](mailto:mohamed.a.hassan23@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mohamed-ahmed-al-ganayny-10463a162) · Cairo, Egypt (UTC+2) · available for remote work
 
