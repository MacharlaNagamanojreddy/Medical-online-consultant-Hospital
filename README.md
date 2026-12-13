<div align="center">

# MedFlow AI

**A multi-agent healthcare platform with separate portals for patients, doctors, hospital administrators and family members.**

![React](https://img.shields.io/badge/React-18-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![OpenAI](https://img.shields.io/badge/AI-OpenAI%20gpt--4o--mini-412991?style=flat-square)

[What it does](#what-it-does) · [Screenshot](#screenshot) · [AI agents](#ai-agents) · [Portals](#portals) · [Architecture](#architecture) · [Quick start](#quick-start) · [Build log](#build-log) · [Status](#status-and-known-issues)

</div>

> **Demonstration project.** MedFlow AI is a software prototype. It is not a medical device, and its AI output must not be used for real diagnosis or treatment.

MedFlow AI gives each person in a hospital workflow their own portal: patients get a health assistant and appointments, doctors get AI-drafted SOAP notes and patient briefings, administrators get bed, staff and billing views, and families get plain-language updates. A single Supabase edge function calls OpenAI and shapes its behaviour by role.

![MedFlow AI sign-in screen with role-based demo access](docs/screenshots/01-sign-in.png)

**Stack:** React 18 · TypeScript · Vite · Tailwind CSS · shadcn/ui · Framer Motion · TanStack Query · React Router 6 · Supabase (Auth, Postgres, Realtime, Edge Functions) · OpenAI `gpt-4o-mini`

## What it does

| Role | What they can do |
|---|---|
| **Patient** | Chat with an AI health assistant, book appointments, see vitals and medications, read notifications |
| **Doctor** | Generate SOAP notes from raw clinical notes, get AI briefing cards before a consultation, manage patients and schedule |
| **Admin** | See a hospital bed grid, review staff rosters, and view billing |
| **Family** | Read plain-language status updates, schedule visits, chat with the care team |

## Screenshot

The sign-in page, captured from a local run. Everything after sign-in needs a Supabase project (see [Quick start](#quick-start)), so no signed-in screens are shown here.

## AI agents

One `ai-agent` edge function ([`supabase/functions/ai-agent`](supabase/functions/ai-agent/index.ts)) calls OpenAI's `gpt-4o-mini` and behaves differently for each role:

| Agent | Used for |
|---|---|
| **Clinical** | SOAP note generation, patient briefings and diagnostic suggestions for doctors |
| **Patient** | Symptom triage, medication reminders and general health questions |
| **Admin** | Discharge trends and resource questions from hospital data |
| **Family** | Translating clinical jargon into plain language |

## Portals

### Doctor portal
- **AI SOAP note generator** turns raw notes into a structured record
- **Briefing cards** summarise a patient's history before a consultation
- **Patient queue** with urgency markers
- **Orders** for medications and tests

### Patient portal
- **AI health bot** in a chat interface
- **Appointments** with specialty-based doctor matching
- **Health snapshot** of vitals and active medications
- **Records** access

### Admin portal
- **Bed management** grid with discharge predictions
- **Operational insights** on admissions and occupancy
- **Staff rostering** with role filters
- **Billing** overview

### Family portal
- **Plain-language updates** on a patient's status
- **Visit scheduling**
- **Care-line chat** for general enquiries

Routes live under `/patient/*`, `/doctor/*`, `/admin/*` and `/family/*` ([`src/App.tsx`](src/App.tsx)).

## Architecture

```mermaid
flowchart TD
    A["User opens app"] --> B["Sign in via Supabase Auth"]
    B --> C{"User role"}

    C -->|"Patient"| D["Patient portal"]
    C -->|"Doctor"| E["Doctor portal"]
    C -->|"Admin"| F["Admin portal"]
    C -->|"Family"| G["Family portal"]

    D --> H["Portal action: chat, appointments, records"]
    E --> H
    F --> H
    G --> H

    H --> I["Call ai-agent edge function"]
    I --> J["OpenAI gpt-4o-mini response"]
    J --> K["Store or read data in Supabase"]
    K --> L["Realtime UI update"]
```

## Quick start

You need Node.js and a Supabase project.

```bash
git clone https://github.com/MacharlaNagamanojreddy/Medical-online-consultant-Hospital.git
cd Medical-online-consultant-Hospital
npm install
```

Create a `.env` file in the project root:

```bash
VITE_SUPABASE_URL=https://<your-project>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<your publishable (anon) key>
```

Apply the migration in [`supabase/migrations`](supabase/migrations), deploy the `ai-agent` edge function with an OpenAI key set as its secret, then start the app:

```bash
npm run dev
```

The sign-in page shows "Quick Demo Access" buttons that fill in demo credentials. Those accounts only work if you create them in your own Supabase project.

## Build log

The project was built over five days. Each day has a write-up:

- [Day 1: database and AI foundation](docs/walkthroughs/day1.md)
- [Day 2: patient agent and appointments](docs/walkthroughs/day2.md)
- [Day 3: doctor agent and SOAP notes](docs/walkthroughs/day3.md)
- [Day 4: hospital and family ecosystem](docs/walkthroughs/day4.md) (plus the [overhaul notes](docs/walkthroughs/day4-overhaul.md))
- [Day 5: UI polish and final integration](docs/walkthroughs/day5.md)

More detail is in [`BUILD_DETAIL.md`](BUILD_DETAIL.md).

## Status and known issues

An honest account of where the code stands today:

- **No hosted demo.** The previous Vercel deployment renders a blank page because `VITE_SUPABASE_URL` is not set there, so the link was removed. Setting the two variables in the Vercel project and redeploying would restore it.
- **Typecheck fails.** `tsc --noEmit -p tsconfig.app.json` reports 12 errors, for example in `PatientBriefingCard.tsx`.
- **Lint fails.** `eslint .` reports 90 errors and 11 warnings.
- **Tests.** The test setup (Vitest) contains a single placeholder test. There is no real coverage yet.
- **Hard-coded second Supabase project.** [`src/integrations/external-supabase/client.ts`](src/integrations/external-supabase/client.ts) contains a project URL and anon key. Anon keys are designed to be public, but the project's row-level security should be reviewed before real data is stored there.

## Authors

- **Macharla Naga Manoj Reddy**: [GitHub](https://github.com/MacharlaNagamanojreddy) · [LinkedIn](https://www.linkedin.com/in/nagamanoj-reddy-8a9888258/)
- **Moksha Macharla**: [GitHub](https://github.com/mokshamacharla)

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Macharla Naga Manoj Reddy.
