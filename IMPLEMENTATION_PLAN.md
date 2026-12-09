# MarketPulse - Implementation Plan

Build order follows the seven milestones in the project brief, front-loading database design (the brief requires the schema/ER review before full backend work) and the scoring engine early enough that everything downstream can use it.

Working agreements:

- Git from day one: feature branches per module, merge to `main` after local verification, no secrets in commits (`.env.example` only).
- Postman collection grows with every endpoint; frontend integration starts only after an endpoint passes in Postman.
- Business logic in `services/`, routes stay thin, one central error handler.

---

## Phase 0 - Setup (Day 1)

| Task | Done when |
|---|---|
| Repo structure (`frontend/`, `backend/`, `demo-website/`, `docs/`) | Pushed to GitHub |
| `.env.example` (MONGO_URI, JWT_SECRET, PORT, CLIENT_URL) | Committed, real `.env` gitignored |
| Express server skeleton + Mongo connection | `GET /api/health` returns 200 |
| React scaffold (Vite/CRA) + Router + Tailwind/Bootstrap | App renders with placeholder routes |

## Milestone 1 - Requirements, UI planning, database design (Days 1-3)

| Task | Done when |
|---|---|
| Application workflow + wireframes for the 13 pages | Wireframes reviewed against the brief's page list |
| Mongoose schemas for all 9 collections | Match [docs/uml/05-er-diagram.md](docs/uml/05-er-diagram.md); validation + indexes defined |
| ER diagram submitted | **Gate: schema sign-off before backend CRUD begins** (explicit brief requirement) |

## Milestone 2 - Frontend foundation (Days 4-8)

| Task | Done when |
|---|---|
| Layout shell: sidebar nav, header, role-aware menu | Navigation renders per role |
| Reusable components: DataTable (pagination/sort), FormField, Modal, Toast, StatCard, Chart wrappers | Used by at least 2 pages each |
| Auth pages (Login/Register) with client validation | Errors shown on empty/invalid input |
| ProtectedRoute wrapper (JWT + role check) | Direct URL access without token redirects to login |
| Dashboard + Companies pages with mock-free wiring | Reading from live APIs as they come up (fallback: empty states) |

## Milestone 3 - Backend core + CRUD (Days 6-11, overlaps M2)

| Task | Done when |
|---|---|
| Auth endpoints (register, login, logout, change password, profile) | Postman pass; bcrypt hashes; JWT issued/verified |
| Role guard middleware | 403 matrix verified for all 4 roles |
| Companies CRUD + search/filter/sort/pagination | All filters in the brief work server-side |
| Contacts CRUD scoped to companies | Contact list per company correct |
| Central error handler + ObjectId validation | Invalid ids return clean 400s |

## Milestone 4 - Leads, tasks, notifications backbone (Days 12-16)

| Task | Done when |
|---|---|
| Leads CRUD with 7-stage status machine + notes + follow-ups | Invalid transitions rejected; notes append-only |
| Assignment + ownership scoping | Rep sees only own leads; manager sees team |
| Tasks CRUD + statuses incl. Overdue computation | Overdue list correct against due dates |
| Socket.IO server + notification records | Lead-assigned event pushes live and persists |

## Milestone 5 - Tracking + intent scoring engine (Days 15-19)

| Task | Done when |
|---|---|
| Demo website (5 pages + brochure download) | Deployable separately |
| `tracker.js` + `POST /api/activities` | Page view/download/enquiry events recorded |
| Scoring service: rule table, cap at 100, classification | Matches the brief's worked example (80 = High) |
| Dedup guard | Replayed identical events do not double-score |
| High-intent notification trigger | Crossing 70 fires Socket.IO + persisted notification |
| Enquiry → optional auto-lead | Enquiry creates lead linked to company/contact |
| Company timeline + score breakdown UI | Per-event points visible on company details |

## Milestone 6 - Campaigns + analytics (Days 20-24)

| Task | Done when |
|---|---|
| Campaigns CRUD with criteria (industry, location, min score, size) | Matching companies auto-listed via CampaignAccounts |
| Campaign performance metrics | Targets, enquiries, conversions, conversion rate |
| Dashboard aggregation pipelines | All 8 KPI cards + 6 required charts from live data |
| Role-scoped analytics | Rep/manager/marketing/admin see permitted slices |
| Due-soon scanner for tasks | Nearing-due tasks notify assignees |

## Milestone 7 - Testing, hardening, deployment (Days 25-28)

| Task | Done when |
|---|---|
| Postman collection over every endpoint, incl. negative cases | Shared in repo/docs |
| Brief's test checklist executed (auth, RBAC, CRUD, scoring, campaigns, analytics, tasks, notifications) | Checklist signed off |
| Frontend failure handling (API down, 401/403, slow loads) | Loading + error states everywhere |
| Deploy: React static host, Express host, MongoDB Atlas, demo site | Working public URL |
| README: install steps, env example, screenshots, API docs | Repo self-explanatory |
| Demo video + presentation | Covers the end-to-end storyline |

---

## Optional extensions (only after the core is green)

1. **AI account summary** - LLM summary of a company's activity timeline.
2. **AI sales assistant** - "which companies should I contact today?" over live data.
3. **Natural-language search** - text query → company filters.
4. **Advanced intent scoring** - frequency, recency, company size, history weighting.
5. **AI campaign generator** - generated campaign descriptions/content.

Each lands as a new service reading existing collections; no core schema changes.

## Risk register

| Risk | Mitigation |
|---|---|
| Scoring done on the frontend (violates brief) | Engine is a backend service; frontend only displays |
| Hardcoded dashboard data | Charts wired only to `/api/analytics/*` aggregation responses |
| Role leaks through direct URLs/API calls | Backend role guard on every route + ownership scoping in services |
| Duplicate activity events inflating scores | Unique dedup index + idempotent ingestion |
| Scope creep into AI features early | Extensions locked behind milestone-7 completion |
| Secrets leaking into the repo | `.env.example` placeholders only; pre-commit check |

## Suggested day-by-day shape (4-week solo build)

Week 1: Phase 0 + M1 + start M3 auth. Week 2: M2 pages + M3 CRUD finish. Week 3: M4 + M5 (the platform's core value). Week 4: M6 + M7 polish, deploy, demo.
