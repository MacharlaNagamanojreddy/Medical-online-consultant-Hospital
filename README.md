<div align="center">

# 🏥 MedFlow AI

**A multi-agent healthcare platform with separate portals for patients, doctors, hospital administrators and family members.**

![React](https://img.shields.io/badge/React-18-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![OpenAI](https://img.shields.io/badge/AI-OpenAI%20gpt--4o--mini-412991?style=flat-square)

[Highlights](#-key-highlights) · [AI agents](#-ai-agent-ecosystem) · [Portals](#%EF%B8%8F-portals--features) · [Tech stack](#%EF%B8%8F-technology-stack) · [Run locally](#-local-development)

**[Live demo](https://maha-beta.vercel.app)**

</div>

> **Demonstration project.** MedFlow AI is a software prototype. It is not a medical device, and its AI output must not be used for real diagnosis or treatment.

MedFlow AI is an AI-driven healthcare management platform that provides distinct, context-aware portals for **Patients**, **Doctors**, **Hospital Administrators** and **Family Members**, all unified by a multi-agent AI ecosystem.

---

## 🌟 Key Highlights

- **Multi-Agent Architecture**: Discrete AI agents tailored for clinical, administrative, and patient support roles.
- **Real-Time Integration**: Built on Supabase for instant data synchronization across all user portals.
- **Premium Design Logic**: High-contrast dark medical theme with fluid animations and responsive layouts.
- **Predictive Intelligence**: AI-powered features like Predictive Discharge and Automated Clinical Summaries.

## 📖 Build History & Walkthroughs

The project was developed over a 5-day intensive build. You can explore the detailed evolution here:

- [📅 Day 1: Database & AI Foundation](./docs/walkthroughs/day1.md)
- [📅 Day 2: Patient Agent & Appointments](./docs/walkthroughs/day2.md)
- [📅 Day 3: Doctor Agent & Clinical SOAP Notes](./docs/walkthroughs/day3.md)
- [📅 Day 4: Hospital & Family Ecosystem](./docs/walkthroughs/day4.md)
- [📅 Day 5: Premium UI & Final Integration](./docs/walkthroughs/day5.md)

---

## 🤖 AI Agent Ecosystem

MedFlow AI leverages a sophisticated `ai-agent` edge function (it calls OpenAI's `gpt-4o-mini`) that powers specialized behavior for each role:

- **Clinical Agent**: Assists doctors with SOAP note generation, patient briefings, and diagnostic suggestions.
- **Patient Agent**: Provides 24/7 symptom triage, medication reminders, and general health question answering.
- **Admin Agent**: Analyzes hospital data for predictive discharge trends and resource optimization.
- **Family Agent**: Translates complex medical jargon into plain language for clear family updates.

---

## 🖥️ Portals & Features

### 🩺 Doctor Portal (The Clinical Hub)
- **AI SOAP Note Generator**: Converts raw clinical notes into professional, structured records automatically.
- **Intelligent Briefing Cards**: Provides a concise AI-generated summary of a patient's entire history before a consultation.
- **Smart Patient Queue**: Real-time tracking of patient status with visual urgency markers.
- **E-Prescribing & Labs**: Integrated order management for medications and diagnostic tests.

### 👤 Patient Portal (The Personal Health Companion)
- **AI Health Bot**: A WhatsApp-style interface for instant health questions and clinical support.
- **Smart Appointments**: Intelligent scheduling with specialty-based doctor matching.
- **Health Snapshot**: Real-time vital monitoring and active medication tracking.
- **Secure Records**: One-tap access to labs, imaging, and past clinical summaries.

### 🏢 Admin Portal (The Hospital Command Center)
- **Predictive Bed Management**: Visual grid of all hospital beds with AI-driven discharge predictions.
- **Operational Insights**: Real-time analytics on admissions, occupancy rates, and staff efficiency.
- **Staff Rostering**: Unified scheduling system with role-based filters (Nurses, MDs, Admins).
- **Billing Intelligence**: Overview of financial operations and billing cycles.

### 👨‍👩‍👧 Family Portal (The Care Circle)
- **Plain-Language Updates**: AI-powered "translation" of clinical statuses into clear, jargon-free updates for family members.
- **Visit Scheduling**: Seamless coordination of hospital visits aligned with facility policies.
- **Direct Care-Line**: Secure communication channel for administrative or general inquiries.

---

## 🛠️ Technology Stack

- **Frontend**: `Vite`, `React 18`, `TypeScript`
- **Styling**: `Tailwind CSS`, `Shadcn UI`, `Lucide Icons`, `Framer Motion`
- **Backend**: `Supabase` (Auth, PostgreSQL, Realtime)
- **AI Microservices**: `Supabase Edge Functions` calling OpenAI `gpt-4o-mini`
- **Data Fetching**: `React Query` (TanStack Query)
- **Navigation**: `React Router v6`

---

## 🚀 Local Development

1. **Prerequisites**: Ensure you have [Node.js](https://nodejs.org/) installed.
2. **Clone & Install**:
   ```bash
   git clone https://github.com/MacharlaNagamanojreddy/Medical-online-consultant-Hospital.git
   cd Medical-online-consultant-Hospital
   npm install
   ```
3. **Environment Setup**:
   - Create a `.env` file in the root directory.
   - Add your credentials:
     ```env
     VITE_SUPABASE_URL=your_supabase_url
     VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
     ```
4. **Run the App**:
   ```bash
   npm run dev
   ```

---

## 🔁 Workflow Diagram

```mermaid
flowchart TD
    A["User Opens App"] --> B["Login via Supabase Auth"]
    B --> C{"User Role"}

    C -->|"Patient"| D["Patient Portal"]
    C -->|"Doctor"| E["Doctor Portal"]
    C -->|"Admin"| F["Admin Portal"]
    C -->|"Family"| G["Family Portal"]

    D --> H["Portal Action (Chat / Appointments / Records)"]
    E --> H
    F --> H
    G --> H

    H --> I["Call ai-agent Edge Function"]
    I --> J["OpenAI Model Response"]
    J --> K["Store/Read Data in Supabase"]
    K --> L["Real-time UI Update"]
```

---

## ✅ Project status

All milestones from the 5-day roadmap are implemented. See the [build history](#-build-history--walkthroughs) for what each day delivered.

---

## 👥 Authors

- **Macharla Naga Manoj Reddy**: [GitHub](https://github.com/MacharlaNagamanojreddy) · [LinkedIn](https://www.linkedin.com/in/nagamanoj-reddy-8a9888258/)
- **Moksha Macharla**: [GitHub](https://github.com/mokshamacharla)
