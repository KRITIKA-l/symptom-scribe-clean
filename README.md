# Symptom Scribe

Symptom Scribe is an AI-powered health and wellness platform for tracking symptoms, health metrics, and daily wellness patterns. It combines guided health logging, personalized insights, brain games, health education, and emergency guidance in one place.

**Live demo:** https://symptom-scribe-clean.netlify.app/

---

## Table of Contents

- [Overview](#overview)
- [Problem](#problem)
- [Solution](#solution)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Setup](#setup)
- [Environment Variables](#environment-variables)
- [Supabase Edge Functions](#supabase-edge-functions)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Contributing](#contributing)
- [Roadmap](#roadmap)
- [Impact](#impact)
- [License](#license)

---

## Overview

Symptom Scribe helps users monitor health data, understand symptoms, and take informed next steps. The app is designed to be calm, fast, and easy to use, with protected dashboard areas for logged-in users and public pages for education and support.

The application includes:

- symptom and metric tracking
- AI-assisted health guidance
- emergency-oriented health pages
- brain games and educational content
- account management and secure authentication

---

## Problem

Health tracking tools are often either too simple or too complicated. Users need something that helps them record symptoms consistently, understand changes over time, and get useful guidance without being overwhelmed.

This project is built around those gaps:

- many people do not track symptoms in a structured way
- health apps often lack clear trends and history views
- users may need guidance on when a situation deserves urgent attention
- educational health content is often disconnected from daily tracking

---

## Solution

Symptom Scribe brings the workflow into one product:

- users can sign in and manage their health profile
- symptoms and health metrics can be tracked in one place
- AI-powered surfaces help users interpret patterns
- health facts and brain games keep the experience engaging
- emergency and disclaimer pages provide clearer context and safety guidance

---

## Key Features

### Health Tracking

- log symptoms and view their history
- track health metrics over time
- see patterns in wellness data
- store information in a dashboard-style experience

### AI Health Assistant

- interact with an AI-assisted health flow
- receive guidance based on the data entered
- use the assistant alongside symptom logging and metrics

### Brain Games

- play short cognitive games
- keep the experience engaging beyond data entry
- support memory and focus exercises

### Health Education

- browse health facts and educational content
- learn through simple, accessible pages
- use supporting articles and reference material

### Account and Security

- secure sign-in and sign-up flows
- protected dashboard routes
- profile and settings management
- password handling with strength checks

### Emergency and Support Pages

- emergency guidance
- disclaimer, privacy, terms, and accessibility pages
- contact page for user communication

---

## Architecture

```mermaid
flowchart TD
  A[Public Pages] --> B[Authentication]
  B --> C[Protected Dashboard]
  C --> D[Health Metrics]
  C --> E[Symptom Tracking]
  C --> F[AI Health Assistant]
  C --> G[History and Profile]
  C --> H[Settings]
  A --> I[Health Education]
  A --> J[Emergency Guidance]
  C --> K[Supabase Backend]
  K --> L[Auth]
  K --> M[Database]
  K --> N[Edge Functions]
```

The app uses a public/private route split:

- public pages handle onboarding, education, and legal content
- protected pages require authentication
- Supabase powers auth and backend data access
- edge functions support server-side workflows

---

## Technology Stack

| Layer | Tools |
| --- | --- |
| Frontend | React, Vite, TypeScript |
| Styling | Tailwind CSS, shadcn/ui |
| Routing | React Router |
| State/Data | TanStack Query |
| Backend | Supabase |
| Auth | Supabase Auth |
| Database | PostgreSQL via Supabase |
| Edge Functions | Supabase Functions |
| Testing | Vitest, Testing Library |
| Deployment | Netlify |

---

## Project Structure

```text
symptom-scribe-clean/
|-- public/
|-- src/
|   |-- components/
|   |-- pages/
|   |-- hooks/
|   |-- integrations/
|   |-- lib/
|   |-- test/
|   `-- main.tsx
|-- supabase/
|   |-- functions/
|   `-- migrations/
|-- package.json
|-- vite.config.ts
`-- README.md
```

---

## Setup

### Prerequisites

- Node.js
- npm
- A Supabase project

### 1. Clone the repository

```bash
git clone https://github.com/mohdmaazgani/symptom-scribe-clean.git
cd symptom-scribe-clean
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy the example environment file:

```bash
cp .env.example .env.local
```

Add the required browser variables:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_publishable_key
```

Notes:

- `VITE_SUPABASE_PUBLISHABLE_KEY` is the preferred browser key.
- `VITE_SUPABASE_ANON_KEY` is accepted only as a legacy fallback.
- Keep edge-function secrets out of `.env.local`.

### 4. Start the development server

```bash
npm run dev
```

Open the local app in your browser at the Vite URL shown in the terminal.

### 5. Build for production

```bash
npm run build
```

### 6. Preview the production build

```bash
npm run preview
```

---

## Environment Variables

### Frontend

| Variable | Description |
| --- | --- |
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Browser key used by the app |
| `VITE_SUPABASE_ANON_KEY` | Legacy fallback if the publishable key is missing |

Only `VITE_` prefixed values are exposed to the browser.

### Supabase Edge Functions

The browser app and edge functions use different environment surfaces. Configure edge secrets in Supabase, not in `.env.local`.

| Secret | Purpose |
| --- | --- |
| `LOVABLE_API_KEY` | AI gateway access for `symptom-analyzer` |
| `SUPABASE_URL` | Server-side Supabase access |
| `SUPABASE_ANON_KEY` | Auth validation for edge functions |
| `SUPABASE_SERVICE_ROLE_KEY` | Admin workflows such as account deletion |
| `TWILIO_ACCOUNT_SID` | Emergency SMS support |
| `TWILIO_AUTH_TOKEN` | Emergency SMS support |
| `TWILIO_PHONE_NUMBER` | Emergency SMS sender number |
| `UPSTASH_REDIS_REST_URL` | Optional distributed rate limiting |
| `UPSTASH_REDIS_REST_TOKEN` | Optional distributed rate limiting |
| `WEBHOOK_SECRET` | Optional webhook cache invalidation |

---

## Supabase Edge Functions

If you want to work with edge functions locally:

```bash
supabase login
supabase link --project-ref <your-project-ref>
supabase secrets set LOVABLE_API_KEY=<your-key>
supabase secrets set SUPABASE_URL=<your-url> SUPABASE_ANON_KEY=<your-anon-key> SUPABASE_SERVICE_ROLE_KEY=<your-service-role-key>
supabase functions serve --env-file supabase/.env.local
```

Available functions include:

- `symptom-analyzer`
- `broadcast-emergency`
- `get-cached-data`
- `invalidate-cache`
- `delete-user-account`

---

## Usage

1. Create an account with email authentication.
2. Log in and open the dashboard.
3. Track symptoms and health metrics.
4. Review history and trends.
5. Explore health facts and brain games.
6. Use the AI assistant and emergency pages when needed.

---

## Troubleshooting

Common issues:

- missing environment variables
- Supabase auth errors
- dependency installation problems
- build or preview failures
- port conflicts

Helpful checks:

- confirm `.env.local` exists
- confirm `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` are present
- restart the dev server after changing environment values
- verify Supabase project settings and auth configuration

---

## FAQ

### Why are my environment variables undefined?

Only `VITE_` variables are exposed to the frontend, and the dev server must be restarted after changes.

### Why can't I log in?

Check your Supabase credentials, user status, and browser variables.

### Why does the app fail to build?

Verify dependency installation, TypeScript errors, and environment setup.

---

## Contributing

Contributions are welcome.

Suggested flow:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run tests and build checks.
5. Open a pull request.

PR checklist:

- tested locally
- no unrelated files changed
- issue linked
- no console errors
- code style followed

---

## Roadmap

- wearable device integration
- conversational health guidance
- medication reminders
- richer analytics dashboards
- doctor-patient collaboration features
- personalized forecasting

---

## Impact

Symptom Scribe is intended to make health tracking more approachable, informative, and actionable. The long-term goal is to help users spot patterns earlier and make better-informed decisions with less friction.

---

## License

This project is licensed under the MIT License.

---

## Author

Developed by **@mohdmaazgani**
