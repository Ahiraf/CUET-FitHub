<div align="center">

# CUET FitHub

### A calmer way for CUET students to move well, live well, and stay connected to their campus gym.

**CUET FitHub brings workouts, gym capacity, classes, trainers, routines, progress, and campus community into one place. Students can plan and track their training, check the gym before they arrive, book a trainer, and report facility issues. Trainers and administrators get the tools they need to support the people using the gym.**

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black&style=for-the-badge" alt="React 19"/>
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white&style=for-the-badge" alt="Vite"/>
  <img src="https://img.shields.io/badge/ASP.NET_Core-8-512BD4?logo=dotnet&logoColor=white&style=for-the-badge" alt="ASP.NET Core 8"/>
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white&style=for-the-badge" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white&style=for-the-badge" alt="Docker Compose"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/roles-Student_%7C_Trainer_%7C_Admin-informational?style=flat-square" alt="roles"/>
  <img src="https://img.shields.io/badge/mode-API_or_local_mock-success?style=flat-square" alt="API or local mock mode"/>
  <img src="https://img.shields.io/badge/campus-CUET-orange?style=flat-square" alt="CUET campus"/>
</p>

<p align="center">
  <sub>
  <a href="#the-problem">The problem</a> ·
  <a href="#the-approach">The approach</a> ·
  <a href="#what-makes-it-different">What makes it different</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#core-experiences">Core experiences</a> ·
  <a href="#the-ai-assistant">AI assistant</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#known-limitations">Limitations</a> ·
  <a href="#run-it-locally">Run it</a> ·
  <a href="#faq">FAQ</a>
  </sub>
</p>

</div>

<br/>

---

## The problem

Campus fitness is rarely difficult because students do not care. It is difficult because the information and routines around it are scattered.

 🏋️ A student wants to train, but does not know whether the gym is crowded before making the trip.

 📅 A class schedule, personal plan, trainer booking, and completed workouts live in separate places, or nowhere at all.

 🤝 A beginner may need guidance, while a regular gym member needs consistency and a clear view of progress.

 🛠️ Equipment issues can go unreported or disappear into informal conversations instead of reaching the people responsible for fixing them.

The result is avoidable friction: fewer completed workouts, less visibility for trainers, and a gym community that is harder to coordinate than it needs to be.

**CUET FitHub treats the gym as a shared campus service, not just a room full of equipment.**

---

## The approach

CUET FitHub is built around three ideas:

<table>
<tr>
<td width="33%" valign="top">

### 1 · Make the next workout obvious

The student dashboard brings together today's routine, workout activity, gym occupancy, classes, and quick actions so a student can move from intention to action without hunting through menus.

</td>
<td width="33%" valign="top">

### 2 · Keep the gym community connected

Students can discover trainers, enroll in classes, request coaching, read announcements, and share facility issues through the same campus-focused experience.

</td>
<td width="33%" valign="top">

### 3 · Give every role the right view

Students, trainers, and administrators use role-aware experiences. Students manage their own fitness journey, trainers manage coaching work, and administrators manage members, applications, notices, and operations.

</td>
</tr>
</table>

The product is intentionally calm: clear status, useful defaults, and enough information to make a good decision without turning fitness into another noisy dashboard.

---

## What makes it different

### 1 · A campus fitness home, not just a workout tracker

The application connects the parts of gym life that are usually separated: exercise planning, routine completion, progress history, classes, trainer support, occupancy, facilities, and community notices.

### 2 · It remains usable before the backend is connected

The frontend can run standalone with a localStorage-backed mock API. When `VITE_API_URL` is configured, the same client contract switches to the ASP.NET Core API. This makes the UI easy to demo and develop while keeping the production path explicit.

### 3 · Occupancy is part of the workout decision

Students can see current gym usage and check in or check out. The occupancy flow respects the configured capacity and prevents a student from creating duplicate active check-ins.

### 4 · Coaching is a workflow, not a contact form

Students can request a trainer and choose a goal and slot. Trainers can review bookings, see confirmed members, and assign routines that students can complete and track.

### 5 · Operations are visible to the people who can act on them

Facility reports become tickets with statuses, while announcements and notifications keep students, trainers, and administrators aware of what needs attention.

---

## How it works

CUET FitHub follows a simple loop: **discover → plan → train → track → improve**.

```mermaid
flowchart LR
    A["Sign in or register"] --> B["See today's dashboard"]
    B --> C["Check gym occupancy\nor explore classes"]
    C --> D["Build a plan or open\nan assigned routine"]
    D --> E["Complete exercises\nand record activity"]
    E --> F["Review progress\nand adjust goals"]
    F --> B

    B --> G["Book a trainer"]
    G --> H["Trainer confirms\nand assigns routine"]
    H --> D

    B --> I["Report facility issue"]
    I --> J["Admin reviews\nand updates ticket"]
```

The public surface introduces the gym and campus community. The authenticated dashboard is the working surface, and the admin and trainer portals provide the operational views behind it.

---

## Architecture

<img width="1752" height="897" alt="CUET FitHub system architecture (1)" src="https://github.com/user-attachments/assets/535d9728-38ce-4667-a992-3be87462d9a5" />


The live application path is:

`React + Vite → ASP.NET Core API → Entity Framework Core → PostgreSQL`

The frontend uses JWT authentication when connected to the backend. If `VITE_API_URL` is not set, it uses the browser-backed mock implementation instead. FitBuddy chat is handled by the server-side `/api/chat` function so provider credentials are not exposed in the browser.

### Engineering decisions worth calling out

- **Shared client contract.** `src/api/index.js` selects either the HTTP client or the local mock while the pages use the same feature-level API.
- **Role-aware authorization.** ASP.NET Identity and JWT claims protect student, trainer, and admin operations at the API boundary.
- **Persistent activity history.** Workout check-offs are stored by user, exercise, and campus-local date, allowing progress views to be rebuilt from durable activity data.
- **Database-first operational workflows.** Classes, bookings, routines, tickets, announcements, occupancy, and trainer applications are stored in PostgreSQL when the real API is enabled.
- **Server-side AI proxy.** AI configuration stays on the server-side function and supports Gemini with an OpenAI fallback configuration.

---

## Core experiences

### Student dashboard

- Overview of the student's current fitness activity and next actions.
- Exercise catalogue and personal workout plan.
- Assigned routine with per-exercise completion tracking.
- Workout history and progress charts.
- Current gym occupancy, capacity, check-in, and check-out.
- Class discovery and enrollment.
- Trainer directory and booking requests.
- Community announcements and notifications.
- Facility issue reporting.
- Profile and settings management.

### Trainer workspace

- Trainer-specific sign-in and dashboard.
- Visibility into bookings and confirmed members.
- Member-focused coaching workflow.
- Routine assignment by member email.
- Nutrition announcements.
- Trainer application approval flow through the admin portal.

### Admin portal

- Separate administrator sign-in.
- Member directory and verification controls.
- Trainer application review and approval or rejection.
- Booking visibility and status management.
- Facility ticket status management.
- Community announcement publishing.

---

## The AI assistant

FitBuddy is an optional conversational assistant exposed through the application's server-side chat function. It can be configured with Gemini and an OpenAI fallback, using the variables in `.env.example`.

The assistant is designed for practical fitness guidance inside the product. It does not replace a trainer or medical professional, and the provider keys remain server-side rather than being bundled into the frontend.

---

## Tech stack

Every layer has a focused responsibility.

<details open>
<summary><strong>Frontend — the student and staff experience</strong></summary>
<br/>

| Layer | Choice | Why |
|-------|--------|-----|
| **Framework** | React 19 | Component-based UI for public pages, dashboards, and portals. |
| **Build tool** | Vite 8 | Fast local development and production bundling. |
| **Routing** | React Router 6 | Public, authenticated, trainer, and admin route handling. |
| **State** | React context and local state | Authentication, toast feedback, and feature-level UI state. |
| **Data access** | HTTP client + local mock API | The frontend can run standalone or connect to the real backend. |

</details>

<details open>
<summary><strong>Backend — the application and security layer</strong></summary>
<br/>

| Layer | Choice | Why |
|-------|--------|-----|
| **API** | ASP.NET Core 8 Web API | Authentication, authorization, feature logic, and HTTP endpoints. |
| **Persistence** | Entity Framework Core | Model-based access to PostgreSQL and database migrations. |
| **Identity** | ASP.NET Core Identity + JWT | Password handling, roles, and bearer-token sessions. |
| **Database** | PostgreSQL 16 | Durable storage for users, plans, bookings, routines, activity, and operations. |
| **Documentation** | Swagger / OpenAPI | Inspect and test the backend API locally. |

</details>

<details open>
<summary><strong>Deployment and integrations</strong></summary>
<br/>

| Layer | Choice | Why |
|-------|--------|-----|
| **Local orchestration** | Docker Compose | Starts PostgreSQL and the API together. |
| **Frontend hosting** | Vercel-compatible SPA | `vercel.json` provides the single-page application rewrite. |
| **Backend hosting** | Render-compatible container | `render.yaml` describes the API and PostgreSQL deployment. |
| **AI endpoint** | Vercel `/api/chat` function | Keeps provider credentials away from the client. |

</details>

---

## Known limitations

The current repository is a working prototype, and its boundaries are worth stating clearly:

- 🧪 **The local mock is not a shared backend.** Data stored through mock mode lives in one browser's localStorage and is not visible to other users or devices.
- 🔐 **Production secrets must be configured separately.** JWT keys, database credentials, CORS origins, and AI keys belong in deployment environment variables, not in source control.
- 🏋️ **Occupancy is application-level occupancy.** It reflects FitHub check-ins and configured baseline values; it is not an automated sensor feed from the physical gym.
- 🤖 **FitBuddy is guidance, not professional advice.** Users should rely on qualified trainers and healthcare professionals for medical, injury, or high-risk exercise decisions.
- 🧰 **Facility operations depend on human follow-through.** The ticket workflow records and surfaces issues, but resolving a physical problem still requires campus staff action.

---

## Run it locally

### Prerequisites

- Node.js **20.19 or newer**
- .NET SDK **8.0**
- PostgreSQL **14 or newer**, or Docker with Docker Compose

### 1 · Start the backend and database with Docker

From the repository root:

```bash
docker compose up --build
```

This starts:

- API: <http://localhost:8080>
- Swagger UI: <http://localhost:8080/swagger>
- PostgreSQL: `localhost:5432`

The API applies EF migrations and seeds demo data on startup.

### 2 · Start the frontend

In a second terminal:

```bash
npm install
npm run dev
```

Open <http://localhost:5173>.

### 3 · Connect the frontend to the real API

The frontend uses the local mock by default when `VITE_API_URL` is absent. To use the backend:

```bash
cp .env.example .env
```

Then set:

```env
VITE_API_URL=http://localhost:8080
```

Restart the Vite dev server after changing the environment file.

### Useful frontend commands

```bash
npm run dev       # start the development server
npm run build     # create a production build in dist/
npm run preview   # preview the production build
```

### Run the backend without Docker

With PostgreSQL running and a `cuetfithub` database available:

```bash
cd backend/CuetFitHub.Api
export ConnectionStrings__Default="Host=localhost;Port=5432;Database=cuetfithub;Username=postgres;Password=postgres"
dotnet run
```

The API applies migrations and seeds data at startup. The exact local URL is printed by `dotnet run`; Swagger is available at `/swagger`.

---

## Project structure

```text
CUET FitHub/
├── src/                         React + Vite frontend
│   ├── pages/                   Student, trainer, admin, and public pages
│   ├── dashboards/              Authenticated dashboard layout and configuration
│   ├── components/              Workout, chart, chat, and shared UI components
│   ├── api/                     HTTP client, mock API, and workout history access
│   ├── context/                 Authentication and toast providers
│   └── styles/                  Dashboard and application styles
│
├── backend/CuetFitHub.Api/      ASP.NET Core 8 backend
│   ├── Controllers/             Auth, training, occupancy, facilities, and admin APIs
│   ├── Data/                    EF Core context and seed data
│   ├── Models/                  Identity and application entities
│   ├── Dtos/                    Request and response contracts
│   ├── Services/                JWT and claims helpers
│   └── Migrations/              PostgreSQL schema migrations
│
├── api/chat.js                  Server-side FitBuddy chat function
├── public/                      Gym imagery, favicon, and static assets
├── docker-compose.yml           Local PostgreSQL + API orchestration
├── render.yaml                  Backend deployment definition
├── vercel.json                  Frontend SPA rewrite
├── DEPLOYMENT.md                Deployment and API connection guide
└── SYSTEM_ARCHITECTURE.md       Hosting and system architecture notes
```

---

## FAQ

<details>
<summary><strong>Can I run the frontend without PostgreSQL?</strong></summary>
<br/>
Yes. Leave `VITE_API_URL` unset and the frontend uses the localStorage-backed mock API. This is useful for UI development and demos. Use the real backend when you need shared, persistent data.
</details>

<details>
<summary><strong>Who can register as a student?</strong></summary>
<br/>
Student registration expects a CUET student email in the format <code>u&lt;studentID&gt;@student.cuet.ac.bd</code>. Trainer applicants use the separate trainer application flow and require administrator review.
</details>

<details>
<summary><strong>What happens when a trainer assigns a routine?</strong></summary>
<br/>
The assigned routine replaces the member's existing assigned routine. The student can then toggle exercise completion, and the activity is recorded against the current campus-local date.
</details>

<details>
<summary><strong>Can students book any trainer?</strong></summary>
<br/>
Students book from the trainer directory. The API validates a selected trainer and creates a pending booking for the trainer or administrator to review.
</details>

<details>
<summary><strong>Is FitBuddy required for the rest of the application?</strong></summary>
<br/>
No. The core FitHub experience—authentication, plans, routines, classes, bookings, occupancy, progress, announcements, and tickets—works independently of the optional chat provider.
</details>

<details>
<summary><strong>Where should I look for deployment details?</strong></summary>
<br/>
See <a href="DEPLOYMENT.md">DEPLOYMENT.md</a> for Docker, Render, Vercel, environment variables, API switching, and production checklist details.
</details>

---

<div align="center">

**CUET FitHub** · Move well. Live well.

</div>
