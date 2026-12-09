# MarketPulse - Architecture

This document describes the architecture of MarketPulse, a MERN-stack B2B sales and marketing intelligence platform inspired by Demandbase. It covers the high-level design (HLD), the major components, how data moves through the system, the security model, and the API surface.

Source requirements: `PROJECT DOCUMENTATION.docx` (MarketPulse project brief).

---

## 1. High-Level Design (HLD)

MarketPulse is three cooperating applications backed by one MongoDB database:

1. **React client** - the sales/marketing web app (dashboard, companies, leads, campaigns, tasks, notifications).
2. **Demo business website** - a small fictional ERP-vendor website with an embedded tracking script that streams visitor events to the backend.
3. **Express REST API** - all business logic, authentication, the intent scoring engine, analytics aggregations, and real-time notifications over Socket.IO.

```mermaid
flowchart TB
    subgraph Clients["Clients"]
        RC["React App<br/>(sales & marketing UI)<br/>React Router + Tailwind + Axios + Recharts"]
        DW["Demo ERP Website<br/>(Home / Product / Pricing / About / Contact)<br/>+ embedded tracking script"]
    end

    subgraph API["Express.js API (Node.js)"]
        MW["Middleware<br/>JWT verify · role guard · validation · error handler"]
        subgraph Controllers["Controllers"]
            AC[Auth]
            UC[Users]
            CC[Companies]
            CTC[Contacts]
            LC[Leads]
            AVC[Activities]
            CPC[Campaigns]
            TC[Tasks]
            NC[Notifications]
            ANC[Analytics]
        end
        subgraph Services["Services"]
            ISS["Intent Scoring Engine<br/>(rule table → 0-100 → Low/Medium/High)"]
            NS["Notification Service<br/>(event rules → record + push)"]
            AS["Analytics Service<br/>(MongoDB aggregation pipelines)"]
            DUP["Dedup Guard<br/>(idempotent activity ingestion)"]
        end
        SIO["Socket.IO gateway<br/>(real-time notifications)"]
    end

    subgraph Data["MongoDB"]
        DB[("Collections:<br/>users · companies · contacts · leads ·<br/>activities · campaigns · campaignAccounts ·<br/>tasks · notifications")]
    end

    RC -->|"REST + JWT (Authorization: Bearer)"| MW
    DW -->|"POST /api/activities<br/>(page views, downloads, enquiry)"| MW
    MW --> Controllers
    Controllers --> Services
    AVC --> DUP --> ISS
    ISS -->|score update| DB
    ISS -->|"high-intent event"| NS
    LC -->|"lead assigned / status change"| NS
    NS --> DB
    NS --> SIO
    SIO -.->|"push"| RC
    Services --> DB
    Controllers --> DB
```

### Request lifecycle (typical API call)

```mermaid
flowchart LR
    A["React page"] --> B["Axios request<br/>+ Bearer token"]
    B --> C["JWT middleware<br/>401 if invalid"]
    C --> D["Role guard<br/>403 if role not allowed"]
    D --> E["Input validation<br/>400 on bad payload"]
    E --> F["Controller<br/>(thin, HTTP only)"]
    F --> G["Service<br/>(business logic)"]
    G --> H["Mongoose model<br/>(schema validation, indexes)"]
    H --> I["Central error handler<br/>+ consistent JSON response"]
```

---

## 2. Component architecture

### 2.1 Frontend (React)

| Layer | Responsibility |
|---|---|
| Pages (13) | Login, Register, Dashboard, Companies, Company Details, Contacts, Leads, Campaigns, Campaign Details, Tasks, Notifications, User Management, Profile |
| Routing | React Router with a `ProtectedRoute` wrapper that checks the JWT and the role before rendering |
| State | Auth context (token, user, role) + per-page server state fetched via Axios |
| Charts | Recharts / Chart.js fed only by `/api/analytics/*` responses - never hardcoded data |
| Tables | Server-side pagination, debounced search, sort by intent score / revenue |
| Realtime | Socket.IO client joins the user's room after login; toasts + notification list update live |

### 2.2 Backend (Express) - folder structure

```
backend/
  config/        # db connection, env loading
  models/        # 9 Mongoose schemas
  controllers/   # thin HTTP handlers, one per resource
  routes/        # route definitions wired to controllers + guards
  middleware/    # auth (JWT), role guard, validate, error handler
  services/      # intentScoring, notifications, analytics, campaign targeting
  utils/         # helpers (ObjectId validation, pagination, scoring table)
  app.js         # express app assembly
  server.js      # http + Socket.IO bootstrap
```

Design rules from the brief:

- Business logic lives in **services**, not routes.
- One **centralized error handler**; consistent HTTP status codes.
- Secrets only in environment variables (`.env` never committed; `.env.example` is).

### 2.3 Intent scoring engine (core differentiator)

Runs entirely on the backend, triggered after every accepted activity event.

| Activity | Points |
|---|---|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visit | +10 |

- Score is **capped/normalized to 100**.
- Classification: **0-39 Low**, **40-69 Medium**, **70-100 High** intent.
- A **dedup guard** (unique session + event-type + time-bucket index) prevents accidental double processing of the same event.
- On entering High intent, the scoring engine emits a domain event that the notification service turns into a Socket.IO push + persisted notification.

### 2.4 Demo website + tracking

A separate small site (Home, Product, Pricing, About, Contact, brochure download). A lightweight `tracker.js` sends events to `POST /api/activities` with a session id and, for this educational build, a simulated company identity chosen through a demonstration form (no IP-based enrichment required).

### 2.5 Notifications

- Persisted in the `notifications` collection (history page) **and** pushed over Socket.IO (real-time).
- Trigger events: high-intent company identified, lead assigned, follow-up task nearing due date, lead status change, campaign reaching its target.

---

## 3. Data model overview

Nine MongoDB collections (full ER diagram: [docs/uml/05-er-diagram.md](docs/uml/05-er-diagram.md)):

| Collection | Responsibility | Key relationships |
|---|---|---|
| users | Application users and roles | referenced by leads, tasks, notifications |
| companies | Target business accounts | 1-N contacts, leads, activities |
| contacts | People at companies | N-1 company |
| leads | Sales opportunities (7 stages) | N-1 company, N-1 contact, N-1 assignee |
| activities | Website activity events | N-1 company |
| campaigns | Marketing campaigns | created-by user |
| campaignAccounts | Join: companies in a campaign | N-1 campaign, N-1 company |
| tasks | Follow-up tasks | N-1 user, optional company/lead |
| notifications | Notification records | N-1 user |

Conventions: Mongoose schemas with required fields, validation, `timestamps: true`, indexes on frequently queried fields (`companies.intentScore`, `companies.industry`, `leads.status`, `activities.companyId + timestamp`).

---

## 4. Security architecture

| Concern | Mechanism |
|---|---|
| Authentication | JWT issued at login; verified in middleware on every protected route |
| Password storage | bcrypt hash only, never plain text |
| Authorization | Role guard middleware (`admin`, `sales_manager`, `sales_rep`, `marketing_manager`); enforced on the backend, mirrored in UI routing |
| Input safety | Backend validation of all payloads; MongoDB ObjectId validation; no sensitive fields in API responses |
| Secrets | Environment variables; `.env.example` committed, `.env` gitignored |
| Data isolation | Sales reps only see assigned companies/leads; role-based query scoping in services |

Role x module access matrix:

| Capability | Admin | Sales Manager | Sales Rep | Marketing Manager |
|---|:-:|:-:|:-:|:-:|
| Manage users / roles | Yes | - | - | - |
| View all companies | Yes | Yes | Assigned only | Yes |
| Assign leads | Yes | Yes | - | - |
| Update lead status | Yes | Yes | Own leads | - |
| Create campaigns | Yes | - | - | Yes |
| Application-wide analytics | Yes | Sales analytics | Own stats | Marketing analytics |

---

## 5. API surface (initial reference)

```
POST   /api/auth/register        POST  /api/companies          POST /api/leads
POST   /api/auth/login           GET   /api/companies/:id      PUT  /api/leads/:id
GET    /api/users                PUT   /api/companies/:id      GET  /api/activities
GET    /api/companies            DELETE/api/companies/:id      POST /api/activities
GET    /api/contacts             POST  /api/contacts           GET  /api/campaigns
POST   /api/campaigns            GET   /api/tasks              POST /api/tasks
GET    /api/notifications        GET   /api/analytics/dashboard
```

Query support on list endpoints: `?search=&industry=&location=&size=&status=&sort=intentScore|revenue&page=&limit=`.

Analytics endpoints are implemented with **MongoDB aggregation pipelines** (leads by status, companies by industry, monthly lead generation, campaign performance, high-intent companies, rep performance).

---

## 6. Deployment view

```mermaid
flowchart TB
    subgraph Dev["Local development"]
        FE1["React dev server :3000"]
        BE1["Express + Socket.IO :5000"]
        M1[("MongoDB local / Atlas")]
        FE1 -->|proxy /api| BE1 --> M1
    end
    subgraph Prod["Deployment (milestone 7)"]
        FE2["React build (static hosting)"]
        BE2["Express API (Node host)"]
        M2[("MongoDB Atlas")]
        DW2["Demo website (static hosting)"]
        FE2 -->|HTTPS| BE2 --> M2
        DW2 -->|HTTPS events| BE2
    end
```

---

## 7. Non-functional architecture decisions

- **Performance:** server-side pagination on every list endpoint; indexes aligned with the filter/sort fields; debounced search; memoized React tables to avoid re-renders.
- **Reliability:** centralized error handler, invalid-ObjectId and missing-record handling, dedup-guarded activity ingestion, scoring recomputed transactionally with the activity insert.
- **Extensibility:** the AI extensions (account summary, sales assistant, NL search, campaign generator) plug in as new services that read the same collections - no schema changes needed for the core.
