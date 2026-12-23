<p align="right">

[![Português](https://img.shields.io/badge/Português-009C3B?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/English-012169?style=for-the-badge)](README.en.md)

</p>

# Vinícius Brito

**Software Developer** · TypeScript · Next.js · Kotlin · PostgreSQL\
Bahia, Brazil · Open to internships & junior roles (remote or on-site)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vin%C3%ADcius-brito-061083408/)

```text
vini@feira $ whoami
B.Sc. Software Engineering · UNIFAN (2026–2030) | Logistics & Automation · Visional
Focus: Full-Stack Web, Android Mobile, Data & AI Agents
```

I build web applications, mobile apps, and automations that solve practical, everyday problems. I started by automating spreadsheets, inventory checks, and label generation in logistics operations — today I build end-to-end products with relational databases, Row Level Security (RLS), automated tests, and generative AI.

## Featured Projects

### [Financees](https://github.com/vini-mbritoo/Financees): personal finance & net-worth management · [Live Demo](https://financees-six.vercel.app)

Full-stack application (Web + Android via Capacitor) unifying accounts, credit cards with installment invoice projections, investments, goals, and bank imports into a conversational experience:\
`OFX/CSV or Open Finance → Normalization & Deduplication → Net Worth & Invoices → AI Copilot`.

- **Financial precision & security.** Monetary values stored strictly as integer cents (never `float`), per-user isolation with PostgreSQL Row Level Security (RLS), `scrypt` password hashing, and HMAC-SHA256 signed `HttpOnly` cookies.
- **Tool-calling AI Copilot.** Google Gemini integration running 8 read-only analytical tools over real user data, with a deterministic local fallback when offline or unconfigured.
- **Open Finance ready.** `.OFX`/`.CSV` import with deduplication and structured Open Finance Brazil integration via Pluggy.
- **Engineering rigor.** Strict TypeScript + Zod validation, Drizzle ORM migrations, Vitest automated test suite, and live production deployment on Vercel.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![Gemini](https://img.shields.io/badge/Gemini_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

### [AlarmeFUTURE](https://github.com/vini-mbritoo/AlarmeFUTURE): native Android alarm app with sensor challenges

**Offline-first** native Android app (no account, no tracking) combining challenge-based alarms, world clock with live weather, stopwatch, and a floating overlay timer.

- **On-device sensor challenges.** 5 dismissal modes including physical exercises tracked via Android `SensorManager` (push-ups, jumping jacks, squats, and steps), dynamic math, anti-paste typing, and memory sequences.
- **Structured persistence.** Unlimited nested folders with breadcrumbs, Room SQLite database with versioned migrations (`1 → 2 → 3 → 4`), and Jetpack DataStore.
- **Native system integration.** *Direct Boot aware* alarm receivers, foreground services, floating mini-timer (`TYPE_APPLICATION_OVERLAY`), and native home screen widget (`AppWidgetProvider`) powered by Open-Meteo.
- **Layered architecture.** Clean separation across `data`, `domain`, `receiver`, `service`, `ui`, and `widget`, with a custom Material 3 design system and unit tests.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![SQLite](https://img.shields.io/badge/Room_SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

### [FITOOD](https://github.com/vini-mbritoo/FITOOD): AI-powered meal tracking & nutrition planner

Mobile-first application (Web + Android via Capacitor) for photo-based meal logging, nutrition label scanning, daily calorie targets (Mifflin-St Jeor / BMI), hydration tracking, and personalized meal plans.

- **Secure multimodal AI.** Meal and label analysis with Google Gemini running inside Supabase Edge Functions (Deno), keeping all sensitive API keys strictly server-side.
- **Database & mobile pipeline.** PostgreSQL with RLS on Supabase, native camera and subscription integrations via Capacitor + RevenueCat, and automated Android APK builds on GitHub Actions.
- **Automated testing.** UI and domain logic tests with Vitest + Testing Library.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

### Other Projects

- **[Freight Cost Calculator (UNIFAN)](https://github.com/vini-mbritoo/Site-Trabalho-UNIFAN)** · [Live Demo](https://calculocusto-vini-1397.vercel.app) — Academic Software Engineering project turning a mathematical freight model into an interactive web calculator with chart and sampling table.

## Tech Stack

**Core:** TypeScript, React, Next.js, Vite, Tailwind CSS, PostgreSQL, Supabase, Drizzle ORM, Kotlin, Jetpack Compose, Git

**Mobile & Testing:** Android (Room, DataStore, Widgets), Capacitor, Vitest, Testing Library, GitHub Actions

**Data, Automation & Other:** Python, C, SQL, Excel, Power BI, Google Gemini API

**Interests:** Generative AI, AI agents, context engineering, and operational workflow automation

## Education & Languages

- **B.Sc. in Software Engineering** · UNIFAN (2026–2030) · **Power BI** (Hashtag Treinamentos)
- **Languages:** Portuguese (native) · English (intermediate — inFlux, book 4/5)
