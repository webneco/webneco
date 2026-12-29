<div align="center">

<img src="https://raw.githubusercontent.com/webneco/webneco/main/header.svg?v=4" width="100%" alt="Aditya Vikram Singh — WebNeco" />

<br/>

<img src="https://raw.githubusercontent.com/webneco/webneco/main/typing.svg?v=6" width="100%" alt="Founder @ WebNeco Infotech · Building CareFlow CMS · 87 repositories, one brick at a time" />

<br/><br/>

[![CareFlow](https://img.shields.io/badge/🏥_CareFlow_CMS-LIVE-12A5A0?style=for-the-badge&labelColor=0A6E6B)](https://careflowcms.tech)
[![Nirmaanly](https://img.shields.io/badge/🚀_Nirmaanly-LIVE-2E9E4F?style=for-the-badge&labelColor=1B6B33)](https://nirmaanly.com)
[![WebNeco](https://img.shields.io/badge/🏢_WebNeco-ACTIVE-FE8A18?style=for-the-badge&labelColor=C25F00)](https://webneco.com)
[![X](https://img.shields.io/badge/@iadityavikram-0D69AB?style=for-the-badge&logo=x&logoColor=white&labelColor=084A78)](https://x.com/iadityavikram)
[![Views](https://komarev.com/ghpvc/?username=webneco&color=D01012&style=for-the-badge&label=BUILDS+VIEWED)](https://github.com/webneco)

</div>

<img src="https://raw.githubusercontent.com/webneco/webneco/main/divider.svg?v=4" width="100%" alt="" />

## 🧱 Parts List

<div align="center">

<img src="https://raw.githubusercontent.com/webneco/webneco/main/manifest.svg?v=6" width="100%" alt="Set 2026 — parts inventory" />

</div>

```javascript
// ╔══════════════════════════════════════════════════════════════╗
// ║  SET 2026 — "THE FOUNDER"                                    ║
// ║  1 minifigure · 87 repositories · 6 years · some assembly   ║
// ╚══════════════════════════════════════════════════════════════╝

const set = {
  minifigure:   "Aditya Vikram Singh — Founder, WebNeco Infotech",
  baseplate:    "Bhopal, India 🇮🇳 → shipping worldwide",

  centrepiece:  "CareFlow CMS — the clinic OS that runs on WhatsApp",
  alsoInTheBox: "Nirmaanly — describe an app in Hindi, get the app",

  studs: {
    frontend:   ["Next.js 16", "React 19", "TypeScript", "Tailwind"],
    backend:    ["Node.js", "Prisma 6", "PostgreSQL", "NextAuth v5"],
    ai:         ["RAG pipelines", "MCP servers", "Claude API", "Gemini"],
  },

  snapsOnto:    ["Indian clinics", "63M SMEs", "Bharat / vernacular", "Global"],
  certifiedFor: ["DPDP Act 2023", "UPI-native", "GST-ready", "Consent + eSign"],
  missingPiece: ["Collabs", "Co-founder conversations", "Consulting"],

  buildStatus:  "🟢 shipping · 🟠 building · 🔵 prototyping",
}

// Warning: contains small parts. Ships to production anyway.
```

<img src="https://raw.githubusercontent.com/webneco/webneco/main/divider.svg?v=4" width="100%" alt="" />

## 🏥 The Big Build — CareFlow CMS

<div align="center">

<img src="https://raw.githubusercontent.com/webneco/webneco/main/careflow.svg?v=4" width="100%" alt="CareFlow CMS — the visit loop" />

</div>

<br/>

**[CareFlow CMS](https://careflowcms.tech)** is a **multi-tenant clinic operating system** for solo doctors and multi-doctor clinics in India — mobile-first, installable as a PWA, and WhatsApp-native from the first booking to the follow-up nudge.

The whole product snaps together on one click. When a doctor taps **Confirm visit**, a single API transaction closes the loop:

- 🧾 sequential **invoice** created (`INV-{year}-{seq}`, PDF rendered on demand — never stored stale)
- ✅ appointment marked **COMPLETED**
- 🔁 **follow-up** scheduled from the next-checkup date
- ⭐ **review request** queued behind a rating gate (≥ 4★ → Google, below → private feedback)
- 💬 **WhatsApp** summary sent to the patient

Everything downstream is fire-and-forget, so a slow WhatsApp API never blocks the doctor's screen.

<div align="center">

| Brick | What clinics get |
|:------|:-----------------|
| 👤 **Patients** | Registration, `CF-` codes, history, allergies, tags, bulk import |
| 📅 **Appointments** | Booking, reschedule, check-in, slot conflict checks, digital consent |
| 🩺 **Consultations** | Vitals, diagnosis, treatment plan, prescriptions, billing line items |
| 🧾 **Billing & Invoices** | Per-clinic sequential numbering, on-demand PDF, payment status |
| 💬 **Engagement** | WhatsApp Cloud API, templates, delivery receipts, two-way inbox |
| ⭐ **Reviews** | Public rating gate that protects the clinic's public score |
| 🔁 **Follow-ups** | Recall rules + daily cron nudges, capped per patient |
| 📣 **Marketing** | Campaigns, audiences, referrals, consent + monthly send caps |
| 📊 **Dashboard & Reports** | Today's queue, revenue trends, funnels |

![Next.js](https://img.shields.io/badge/Next.js_16-0A1420?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-0D69AB?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-0D69AB?style=flat-square&logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma_6-FE8A18?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-2E9E4F?style=flat-square&logo=postgresql&logoColor=white)
![NextAuth](https://img.shields.io/badge/NextAuth_v5-D01012?style=flat-square)
![WhatsApp](https://img.shields.io/badge/WhatsApp_Cloud_API-2E9E4F?style=flat-square&logo=whatsapp&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0D69AB?style=flat-square&logo=razorpay&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8B5CF6?style=flat-square&logo=googlegemini&logoColor=white)
![PWA](https://img.shields.io/badge/Installable_PWA-8B5CF6?style=flat-square&logo=pwa&logoColor=white)
![DPDP](https://img.shields.io/badge/DPDP_Act_2023-12A5A0?style=flat-square)

**Multi-tenant by design** — every row carries a `clinicId`, every API route resolves the session first. There is no cross-clinic query path.

</div>

<img src="https://raw.githubusercontent.com/webneco/webneco/main/divider.svg?v=4" width="100%" alt="" />

## 🪣 The Parts Bin

<div align="center">

<img src="https://raw.githubusercontent.com/webneco/webneco/main/work.svg?v=5" width="100%" alt="What I've built, by domain" />

</div>

**87 repositories**, including **22 public** as of **29 Dec 2026**. TypeScript is the most common primary language. The work spans nine domains.

- 🤖 **AI & agents** — RAG pipelines, MCP servers, voice agents, guardrails, agent paywalls
- 🧰 **SaaS & CRM** — billing and invoicing, tutoring platforms, gig marketplaces, scoring apps
- 🛍 **Commerce** — jewellery, local business and deal sites
- 🏗 **Platform** — Nirmaanly, WebNeco, shared infra
- 🏥 **Healthcare** — CareFlow, clinic management, pharma connect
- 🏘 **Real estate** — listings, capital, Bhopal property management
- 💳 **Fintech** — payments, crypto, decentralised auth
- ⚙️ **Automation** — bidding bots, outreach, WhatsApp tooling
- 🌾 **Bharat & sport** — vernacular mandi price alerts for farmers, sports platforms

Most of these are private client and product work. Browse the [public repositories](https://github.com/webneco?tab=repositories).

### Fresh bricks, December 2026

- **[AdRekha](https://github.com/webneco/adrekha)**: a small open-weight model that screens Indian health and wellness ads before they are published
- **[NakshaBench](https://github.com/webneco/nakshabench)**: fictional village maps that test how well multimodal models read a map
- **[Shutter](https://github.com/webneco/shutter)**: answer one doubtful customer by voice, get today's shop video
- **[Nirmaanly API examples](https://github.com/webneco/nirmaanly-examples)**: generate a React website from Node.js or Python
- **[Onboarding Case Reviewer](https://github.com/webneco/multi-agent-onboarding-case-reviewer)**: typed agents, a supervisor and a hash-chained audit trail
- **[Handover Bot](https://github.com/webneco/handover-bot)**: a Grok Bot that turns another bot's long chat into a short handover note

<img src="https://raw.githubusercontent.com/webneco/webneco/main/divider.svg?v=4" width="100%" alt="" />

## 🧰 The Stack I Ship With

<div align="center">

<img src="https://raw.githubusercontent.com/webneco/webneco/main/stack.svg?v=4" width="100%" alt="The stack I ship with" />

<br/><br/>

<img src="https://skillicons.dev/icons?i=react,nextjs,ts,js,tailwind,nodejs,express,prisma,postgres,mongodb,supabase,python,docker,git,vercel&theme=dark&perline=15" />

<br/><br/>

![OpenAI](https://img.shields.io/badge/OpenAI_API-2E9E4F?style=flat-square&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-FE8A18?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-12A5A0?style=flat-square)
![RAG](https://img.shields.io/badge/RAG_Pipelines-8B5CF6?style=flat-square)
![MCP](https://img.shields.io/badge/MCP_Servers-D01012?style=flat-square)
![Resend](https://img.shields.io/badge/Resend-0A1420?style=flat-square&logo=resend&logoColor=white)
![Redis](https://img.shields.io/badge/Upstash_Redis-A8E10C?style=flat-square&logo=upstash&logoColor=black)

</div>

<img src="https://raw.githubusercontent.com/webneco/webneco/main/divider.svg?v=4" width="100%" alt="" />

## 🚀 Sets On The Shelf

| Project | Description | Stack | Status |
|:--------|:------------|:------|:------:|
| [🏥 CareFlow CMS](https://careflowcms.tech) | Multi-tenant clinic OS · WhatsApp-native · installable PWA | Next.js · Prisma · PostgreSQL · WhatsApp Cloud API | 🟢 **Live** |
| [🚀 Nirmaanly](https://nirmaanly.com) | AI no-code builder · Hindi-first · UPI-native · DPDP | React · Supabase · Razorpay · Claude | 🟢 **Live** |
| [🏢 WebNeco](https://webneco.com) | SaaS & AI automation agency · 40+ products · 30+ clients | MERN · AI · SEO | 🟢 **Active** |

### Public projects

| Project | What it does |
|:--------|:-------------|
| [AgentPaywall SDK](https://github.com/webneco/agentpaywall-sdk) | TypeScript middleware for pay-per-request Node.js APIs using HTTP 402 and USDC on Solana |
| [Bifrost Session Guard](https://github.com/webneco/bifrost-session-guard) | Go plugin that detects looping AI agent sessions and can stop them individually |
| [Briefly](https://github.com/webneco/briefly) | Pre-meeting research agent that checks each claim against its cited source |
| [NagarSetu](https://github.com/webneco/nagarsetu) | Open-weight model and agent skill for routing Chandigarh civic complaints to the responsible department |
| [Invoice Master Roll](https://github.com/webneco/invoice-master-roll) | Office billing app for vendors, materials, labour rates, and print-ready records |

<img src="https://raw.githubusercontent.com/webneco/webneco/main/divider.svg?v=4" width="100%" alt="" />

## 🏆 Impact

<div align="center">

|  | Metric | Result |
|:--|:-------|:-------|
| 🏥 | Healthcare | **20+ clinics** · CareFlow CMS in production |
| 🚀 | SaaS Products Shipped | **40+** across industries |
| 🏢 | Clients Served | **30+ businesses** |
| ⚡ | Page Load Cut | **12s → 1.2s** · Traffic **+340%** |
| 🤖 | Events / Day | **2.4M+** real-time |
| 💰 | Client Savings | **₹5L+/month** via AI automation |

</div>

<img src="https://raw.githubusercontent.com/webneco/webneco/main/divider.svg?v=4" width="100%" alt="" />

## 📊 Build Log

<div align="center">

<img src="https://raw.githubusercontent.com/webneco/webneco/main/buildlog.svg?v=6" width="100%" alt="Primary languages across 87 repositories, led by TypeScript (39)" />

<br/>

[![Followers](https://img.shields.io/github/followers/webneco?style=for-the-badge&label=FOLLOWERS&labelColor=0A1420&color=D01012)](https://github.com/webneco?tab=followers)
[![Stars](https://img.shields.io/github/stars/webneco?style=for-the-badge&label=STARS&labelColor=0A1420&color=F2CD37)](https://github.com/webneco?tab=repositories)
[![Repos](https://img.shields.io/badge/PUBLIC_REPOS-22-2E9E4F?style=for-the-badge&labelColor=0A1420)](https://github.com/webneco?tab=repositories)
[![Total repositories](https://img.shields.io/badge/TOTAL_REPOS-87-0D69AB?style=for-the-badge&labelColor=0A1420)](https://github.com/webneco)

<br/>

<img src="https://raw.githubusercontent.com/webneco/webneco/main/timeline.svg?v=6" width="100%" alt="65 repositories created from January 2026 through December 2026" />

</div>

## 🐍 Contribution Snake

<div align="center">

<img src="https://raw.githubusercontent.com/webneco/webneco/output/github-contribution-grid-snake-dark.svg" alt="Snake" />

</div>

<img src="https://raw.githubusercontent.com/webneco/webneco/main/divider.svg?v=4" width="100%" alt="" />

## 🤝 Snap A Brick On

<div align="center">

[![CareFlow](https://img.shields.io/badge/Try_CareFlow_CMS-12A5A0?style=for-the-badge&labelColor=0A6E6B)](https://careflowcms.tech)
[![Nirmaanly](https://img.shields.io/badge/Try_Nirmaanly-2E9E4F?style=for-the-badge&labelColor=1B6B33)](https://nirmaanly.com)
[![WebNeco](https://img.shields.io/badge/WebNeco_Infotech-FE8A18?style=for-the-badge&labelColor=C25F00)](https://webneco.com)
[![X](https://img.shields.io/badge/Follow_on_X-0D69AB?style=for-the-badge&logo=x&logoColor=white&labelColor=084A78)](https://x.com/iadityavikram)

</div>

<div align="center">

<img src="https://raw.githubusercontent.com/webneco/webneco/main/footer.svg?v=4" width="100%" alt="Building from Bhopal, brick by brick" />

</div>
