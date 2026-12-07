# 🏠 Real Estate Site — SWE Group 13 (Kanban)

A web platform where visitors can search and filter property listings, registered users can save favorites and contact agents, agents can publish and manage listings with analytics, and administrators moderate content.

> Software Engineering course project · Manisa Celal Bayar University · Group 13 · Methodology: **Kanban**

## 👥 Team

| Student ID | Name | GitHub | Main Area | Kanban Role |
|---|---|---|---|---|
| 220316040 | Ferhat Baydır | [@Ferhtbydr269](https://github.com/Ferhtbydr269) | Repo / DevOps, CI, integration, report editing | Flow Manager |
| 220316082 | Burak Sartık | [@sartikb](https://github.com/sartikb) | Backend — auth, users, admin, agent analytics | Developer |
| 220316022 | Furkan Çetin | [@FurkannCetin](https://github.com/FurkannCetin) | Backend — database, listings, search, favorites, messaging | Developer |
| 220316031 | Afra İnanç | [@afrainanc](https://github.com/afrainanc) | Frontend — pages, API integration | Developer |
| 220316073 | Adile Nisa Güngör | [@nisagungor](https://github.com/nisagungor) | UI/UX (Figma), UML diagrams, frontend components | Service Request Manager |

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + Vite, React Router, Axios, Tailwind CSS |
| Backend | Node.js 22, Express.js, JWT, bcryptjs, Multer, express-validator |
| Database | MongoDB (Atlas free tier) + Mongoose |
| Testing | Jest, Supertest, mongodb-memory-server (backend) · Vitest (frontend) |
| Design | Figma |
| Process | GitHub Projects (Kanban board), GitHub Issues & Milestones |
| CI | GitHub Actions |

## ✨ Scope (MoSCoW)

| ID | Feature | Priority |
|---|---|---|
| FR-01 | Property search & filtering (city, price, m², rooms) — no login required | Must |
| FR-02 | Registration / login with JWT, role-based access (user, agent, admin) | Must |
| FR-03 | Listing management — create, edit, delete, unpublish, image upload | Must |
| FR-04 | Property detail page | Must |
| FR-05 | Favorites | Should |
| FR-06 | Agent dashboard — views & favorites statistics | Should |
| FR-07 | Admin moderation — block users, delete comments, review flagged listings | Should |
| FR-08 | Messaging between users and agents | Should |
| FR-09 | Reviews & comments on listings | Could |
| FR-10 | Map view of listings (Leaflet / OpenStreetMap) | Could |
| — | Virtual tours, online payments | Won't |

## 📁 Repository Structure

```
SweProject-group-13/
├── .github/            Issue & PR templates, CI workflows
├── docs/               Report sections, diagrams, meeting notes
│   ├── diagrams/       Use case, class, sequence, state diagrams
│   └── meetings/       Weekly meeting notes
├── backend/            Express + Mongoose REST API
└── frontend/           React + Vite client
```

## 🔄 Process — Kanban

Work is tracked on the GitHub Projects board: **Backlog → Ready → In Progress → Review → Testing → Done**.

- Every task is an **issue**; every change goes through a **pull request** reviewed by at least one teammate.
- **WIP limits:** In Progress ≤ 5 (one item per person), Review ≤ 3, Testing ≤ 3.
- **Cadences:** Monday Replenishment · Thursday Standup · Sunday Delivery Review & Retrospective.

Details: [docs/process-kanban.md](docs/process-kanban.md) · How to contribute: [CONTRIBUTING.md](CONTRIBUTING.md)

## 🗓️ Milestones

| Milestone | Due | Goal |
|---|---|---|
| M1 — Analysis & Planning | 13 Dec 2026 | Repo & board ready, feasibility, requirements, project skeletons |
| M2 — Design & Core Backend | 20 Dec 2026 | Architecture, API design, UML diagrams, Figma, auth & listing CRUD |
| M3 — Features & Testing | 27 Dec 2026 | Search, favorites, agent/admin panels, messaging, tests |
| M4 — Integration & Report | 3 Jan 2027 | Integrated system, final IEEE report submitted |

## 🚀 Getting Started

> Setup instructions will be added as the backend and frontend skeletons are created (see [backend/README.md](backend/README.md) and [frontend/README.md](frontend/README.md)).
