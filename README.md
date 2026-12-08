<div align="center">

# 🧬 ThyroBiomeAI
### *Clinical Thyroid & Gut-Axis Support Platform with Lab OCR, Deterministic Safety Engine & Grok 3 AI*

<p>
  <a href="https://thyrobiomeai.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/LIVE_PLATFORM-Vercel-0F766E?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Platform" />
  </a>
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/Prisma_%2B_Neon-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/NextAuth_v5-7C3AED?style=for-the-badge" alt="NextAuth" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />
</p>

**Combines automated lab blood-report parsing, deterministic clinical safety guardrails, Grok 3 AI biomarker interpretation, and 5-day precision nutrition plans across separate Patient & Clinician portals.**

</div>

---

## 🧠 Clinical Intelligence Pipeline

```mermaid
flowchart LR
    UP[Patient Report Upload · Vercel Blob] --> OCR[Lab Parser · pdf-parse]
    OCR --> REV[Patient Review & Verification]
    REV --> SAFE[Deterministic Safety Engine · safety.ts]
    SAFE -->|Red-Flag Alerts| ADM[Admin / Clinician Dashboard]
    SAFE -->|Validated Biomarkers| AI[Grok 3 Clinical Interpretation]
    AI --> DIET[5-Day Precision Diet & Gut-Health Plan]
    AI --> DB[(Neon PostgreSQL · Prisma)]
```

---

## ✨ Key Modules

| Portal | Routes & Capabilities |
| :--- | :--- |
| **Patient Portal** (`/patient/*`) | `dashboard`, `report/upload`, `report/review`, `reports`, `analysis`, `diet-plan`, `gut-health`, `lifestyle`, `history`, `profile` |
| **Clinician / Admin Portal** (`/admin/*`) | `dashboard`, `alerts`, `analytics`, `patients`, `reports`, `settings` |
| **Deterministic Safety Engine** | `src/lib/medical/safety.ts` enforces deterministic threshold rules prior to LLM synthesis, backed by Vitest suites (`tests/safety-engine.test.ts`, `tests/lab-utils.test.ts`) |
| **Document Storage & Auth** | Vercel Blob report storage (`/api/reports/upload`) and NextAuth v5 beta role-aware authentication |

---

## 🛠️ Tech Stack

- **Frontend**: Next.js 16.3.3 · React 19.2.8 · TypeScript · Tailwind CSS v4 · Radix UI · Recharts · Zod
- **Backend & AI**: Next.js App Router API · Grok 3 AI · `pdf-parse` · Vercel Blob (`@vercel/blob`)
- **Database & Auth**: Prisma 6.19.3 · Neon PostgreSQL (`prisma/schema.prisma`, `seed.ts`) · NextAuth v5 (`next-auth`)
- **Testing**: Vitest

---

## 🚀 Local Setup

```bash
git clone https://github.com/AdeepMohamed/Thyrobiomeai.git
cd Thyrobiomeai
npm install
npx prisma generate
npx prisma db push
npm run dev
```

Run unit tests:

```bash
npm test
```

---

<div align="center">
  <sub>Built by <a href="https://github.com/AdeepMohamed">Adeep Mohamed P</a> • <a href="https://thyrobiomeai.vercel.app">Live Platform</a></sub>
</div>
