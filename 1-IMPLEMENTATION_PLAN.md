# MarketPulse - Implementation Plan

This plan is organised by module and task, not by date. Each module lists what it depends on, its tasks (backend, frontend, tests), and a "Done when" check. Work modules in dependency order; modules with no dependency between them can run in parallel.

Working agreements:

- Git from the start: one feature branch per module, merge to `main` after local verification, no secrets in commits (`.env.example` only).
- Postman collection grows with every endpoint. Frontend integration for an endpoint starts only after it passes in Postman.
- Business logic lives in `services/`, routes stay thin, one central error handler.
- Tick a task only when its "Done when" check passes.

## Module map

| ID | Module | Depends on | Brief milestone(s) |
|---|---|---|---|
| M0 | Project foundation | none | Setup |
| M1 | Database design and schema sign-off | M0 | 1 |
| M2 | Authentication and user management | M1 gate | 3 |
| M3 | Company and account management | M2 | 3 |
| M4 | Contacts and lead management | M3 | 3, 4 |
| M5 | Tasks and real-time notifications | M2, M4 | 4 |
| M6 | Website activity tracking | M3 | 5 |
| M7 | Buying intent scoring engine | M6, M5 (notifications) | 5 |
| M8 | Marketing campaigns | M3, M7 | 6 |
| M9 | Analytics dashboard | M4, M7, M8 | 6 |
| M10 | Frontend shell and shared components | M0 (grows with each module) | 2 |
| M11 | Testing, hardening and deployment | all | 7 |
| M12 | Optional AI extensions | M11 green | optional |

Gate rule: **no backend CRUD (M2 onward) starts until the M1 schema sign-off is done.** This is an explicit requirement in the brief.

---

## M0 - Project foundation

| Task | Done when |
|---|---|
| [ ] Repo structure (`frontend/`, `backend/`, `demo-website/`, `docs/`) | Pushed to GitHub |
| [ ] `.env.example` (MONGO_URI, JWT_SECRET, PORT, CLIENT_URL); real `.env` gitignored | Committed; `.env` ignored |
| [ ] Express server skeleton, Mongo connection, central error handler, CORS | `GET /api/health` returns 200 |
| [ ] React scaffold (Vite) with Router and Tailwind/Bootstrap | App renders with placeholder routes |
| [ ] Postman collection and environment created | Health request saved |

## M1 - Database design and schema sign-off

| Task | Done when |
|---|---|
| [ ] Application workflow and wireframes for the 13 pages | Reviewed against the brief's page list |
| [ ] Mongoose schemas for all 9 collections with validation | Match [docs/uml/05-er-diagram.md](docs/uml/05-er-diagram.md) |
| [ ] Indexes defined (unique dedup index on activities, company search, lead owner) | Index plan in the ER doc is implemented |
| [ ] ER diagram submitted and approved | **Gate: sign-off recorded before M2 starts** |

## M2 - Authentication and user management

Depends on: M1 gate. Roles: Admin, Sales Manager, Sales Representative, Marketing Manager.

| Task | Done when |
|---|---|
| [ ] Backend: register, login, logout, change password, profile | Postman pass; bcrypt hashes; JWT issued and verified |
| [ ] Backend: role guard middleware and `requireRole(...)` | 403 matrix verified for all 4 roles |
| [ ] Backend: admin user management (create, deactivate, assign role) | Only Admin can call; deactivated users cannot log in |
| [ ] Frontend: Login and Register pages with client validation | Errors shown on empty or invalid input |
| [ ] Frontend: auth context and `ProtectedRoute` (JWT + role check) | Direct URL access without a token redirects to login |
| [ ] Tests: wrong password, expired token, role escalation attempt | All rejected with clean 401/403 |

## M3 - Company and account management

Depends on: M2.

| Task | Done when |
|---|---|
| [ ] Backend: Companies CRUD | Create, read, update, delete work per role |
| [ ] Backend: search, filter (industry, location, size, score range), sort, pagination | All brief filters work server-side |
| [ ] Backend: ObjectId validation | Invalid ids return clean 400s |
| [ ] Frontend: Companies list (DataTable, filters, pagination) | Reads from live API; empty state handled |
| [ ] Frontend: Company details page shell (profile, contacts, leads, timeline tabs) | Tabs render; later modules fill them |
| [ ] Tests: filters combined, pagination edges | Correct counts and order |

## M4 - Contacts and lead management

Depends on: M3.

| Task | Done when |
|---|---|
| [ ] Backend: Contacts CRUD scoped to a company | Contact list per company is correct |
| [ ] Backend: Leads CRUD with 7-stage status machine | Invalid transitions rejected |
| [ ] Backend: lead notes (append-only) and follow-up dates | Notes cannot be edited or deleted |
| [ ] Backend: assignment and ownership scoping | Rep sees own leads; manager sees team; admin sees all |
| [ ] Frontend: Contacts tab, Leads list, lead details with pipeline and notes | Stage change and notes work end to end |
| [ ] Tests: ownership leak checks | Rep cannot read another rep's lead by id |

## M5 - Tasks and real-time notifications

Depends on: M2, M4.

| Task | Done when |
|---|---|
| [ ] Backend: Tasks CRUD with statuses and computed Overdue | Overdue list correct against due dates |
| [ ] Backend: due-soon scanner | Tasks nearing due notify assignees |
| [ ] Backend: Socket.IO server with JWT-authenticated connections | Unauthenticated socket is rejected |
| [ ] Backend: notification records (create, list, mark read) | Persisted and fetchable after reconnect |
| [ ] Backend: lead-assigned event | Pushes live and persists |
| [ ] Frontend: Tasks page, notification bell, toast on live event | Live notification shows without refresh |
| [ ] Tests: offline user receives stored notification on next login | Verified |

## M6 - Website activity tracking

Depends on: M3.

| Task | Done when |
|---|---|
| [ ] Demo ERP website (5 pages plus brochure download) | Deployable separately |
| [ ] `tracker.js` snippet (page view, download, enquiry events) | Events post to the API from the demo site |
| [ ] Backend: `POST /api/activities` with company resolution | Event stored against the right company |
| [ ] Backend: dedup guard (unique index plus idempotent ingestion) | Replayed identical events are stored once |
| [ ] Backend: enquiry to optional auto-lead | Enquiry creates a lead linked to company and contact |
| [ ] Frontend: company activity timeline | Events listed newest first |
| [ ] Tests: malformed payload, unknown company, replay | Clean errors; no duplicates |

## M7 - Buying intent scoring engine

Depends on: M6; M5 for the high-intent notification.

| Task | Done when |
|---|---|
| [ ] Backend: scoring service with rule table (points per event type) | Rules live in one config, not scattered |
| [ ] Backend: cap at 100 and classify Low / Medium / High | Matches the brief's worked example (80 = High) |
| [ ] Backend: recompute on each new activity | Company score updates after ingestion |
| [ ] Backend: high-intent trigger | Crossing 70 fires Socket.IO plus a persisted notification once |
| [ ] Backend: score breakdown endpoint | Returns per-event points |
| [ ] Frontend: score badge and breakdown panel on company details | Per-event points visible |
| [ ] Tests: unit tests for every rule, cap, threshold crossing | All pass; scoring never runs on the frontend |

## M8 - Marketing campaigns

Depends on: M3, M7.

| Task | Done when |
|---|---|
| [ ] Backend: Campaigns CRUD with criteria (industry, location, min score, size) | Marketing Manager and Admin only |
| [ ] Backend: audience matching into CampaignAccounts | Matching companies auto-listed |
| [ ] Backend: performance metrics (targets, enquiries, conversions, conversion rate) | Numbers match seeded data |
| [ ] Frontend: Campaigns list, create form, campaign details with audience and metrics | End-to-end flow works |
| [ ] Tests: criteria edge cases, empty audience | Correct handling |

## M9 - Analytics dashboard

Depends on: M4, M7, M8.

| Task | Done when |
|---|---|
| [ ] Backend: MongoDB aggregation pipelines under `/api/analytics/*` | 8 KPI values and 6 chart datasets returned |
| [ ] Backend: role-scoped analytics | Rep, manager, marketing, admin see permitted slices only |
| [ ] Frontend: dashboard with 8 KPI cards and 6 charts (Recharts / Chart.js) | All wired to live API responses, nothing hardcoded |
| [ ] Tests: seeded dataset gives known totals | KPIs match hand calculation |

## M10 - Frontend shell and shared components

Starts with M0 and grows alongside each module.

| Task | Done when |
|---|---|
| [ ] Layout shell: sidebar, header, role-aware menu | Navigation renders per role |
| [ ] Reusable components: DataTable, FormField, Modal, Toast, StatCard, Chart wrappers | Each used by at least 2 pages |
| [ ] Global API client (Axios) with auth header and 401/403 handling | Expired token redirects to login |
| [ ] Loading, empty and error states | Every page has all three |

## M11 - Testing, hardening and deployment

Depends on: all core modules.

| Task | Done when |
|---|---|
| [ ] Postman collection covers every endpoint incl. negative cases | Exported into `docs/` |
| [ ] Execute the brief's test checklist (auth, RBAC, CRUD, scoring, campaigns, analytics, tasks, notifications) | Checklist signed off |
| [ ] Frontend failure handling (API down, 401/403, slow loads) | Verified manually |
| [ ] Seed script with realistic jewellery-industry demo data | One command fills the database |
| [ ] Deploy: React static host, Express host, MongoDB Atlas, demo site | Working public URLs |
| [ ] README: install steps, env example, screenshots, API docs | Repo is self-explanatory |
| [ ] Demo video and presentation | Covers the end-to-end storyline |

## M12 - Optional AI extensions (only after M11 is green)

| Task | Done when |
|---|---|
| [ ] AI account summary: LLM summary of a company's activity timeline | Summary shown on company details |
| [ ] AI sales assistant: "which companies should I contact today?" | Answers from live data |
| [ ] Natural-language search: text query to company filters | Query maps to the M3 filters |
| [ ] Advanced intent scoring: frequency, recency, company size, history | Behind a flag; base rules unchanged |
| [ ] AI campaign generator: generated campaign descriptions | Draft saved to a campaign |

Each extension is a new service reading existing collections; no core schema changes.

---

## Risk register

| Risk | Mitigation |
|---|---|
| Scoring done on the frontend (violates brief) | Engine is a backend service (M7); frontend only displays |
| Hardcoded dashboard data | Charts wired only to `/api/analytics/*` (M9) |
| Role leaks through direct URLs or API calls | Role guard on every route plus ownership scoping in services (M2, M4) |
| Duplicate activity events inflating scores | Unique dedup index and idempotent ingestion (M6) |
| Scope creep into AI features early | M12 locked behind M11 completion |
| Secrets leaking into the repo | `.env.example` placeholders only; pre-commit check |
