# MarketPulse - AI-Powered B2B Sales & Marketing Intelligence Platform

MarketPulse is a full-stack B2B SaaS application (MERN) that helps a business identify potential customer companies, track their engagement, calculate buying-intent scores, and prioritize sales opportunities. It is an educational implementation of the core concepts behind account-based marketing (ABM) platforms such as Demandbase.

**Project scenario:** a company selling ERP software to jewellery businesses (manufacturers, wholesalers, retailers) needs one platform to centralize accounts, track interest, and convert high-intent companies into customers.

## Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, React Router, Tailwind CSS / Bootstrap, Axios, Recharts / Chart.js |
| Backend | Node.js, Express.js, REST API, JWT, bcrypt, Mongoose |
| Database | MongoDB (Atlas or local) |
| Realtime | Socket.IO notifications |
| Tooling | Git/GitHub, Postman, Multer (uploads) |

## Documentation

| Document | Contents |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | System architecture, High-Level Design (HLD) diagram, components, data flows, security, API surface |
| [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) | Milestone-by-milestone build plan with tasks, acceptance criteria and risks |
| [docs/uml/01-use-case.md](docs/uml/01-use-case.md) | Use case diagram (all four roles + website visitor) |
| [docs/uml/02-class-diagram.md](docs/uml/02-class-diagram.md) | Class / domain model diagram (schemas + services) |
| [docs/uml/03-sequence-diagrams.md](docs/uml/03-sequence-diagrams.md) | Sequence diagrams (auth, activity-to-score, campaigns, leads) |
| [docs/uml/04-activity-diagrams.md](docs/uml/04-activity-diagrams.md) | Activity / state diagrams (intent scoring, lead lifecycle) |
| [docs/uml/05-er-diagram.md](docs/uml/05-er-diagram.md) | ER diagram of the nine MongoDB collections |

All diagrams are Mermaid and render directly on GitHub.

## Core modules

1. Authentication and user management (JWT + role-based access)
2. Company and account management
3. Contact and lead management (7-stage pipeline)
4. Website activity and visitor tracking (demo ERP website + tracking script)
5. Buying intent scoring engine (rule-based, normalized to 100)
6. Marketing campaign management (audience targeting)
7. Analytics dashboard (MongoDB aggregation pipelines)
8. Task management and real-time notifications (Socket.IO)

Optional advanced extensions: AI account summaries, AI sales assistant, natural-language search, advanced intent scoring, AI campaign generator.

## Roles

- **Admin** - full access, user and system management
- **Sales Manager** - team, lead assignment, sales analytics
- **Sales Representative** - assigned companies, leads, follow-ups
- **Marketing Manager** - campaigns, audiences, marketing analytics
