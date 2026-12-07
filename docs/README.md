# Documentation & Report Plan

The final deliverable is an **IEEE-format "Software Engineering Report"** (same structure as the reference Scrum report, adapted to **Kanban**). Each section is first written as a Markdown file in this folder via a pull request, then compiled into the final report in Milestone M4.

> Language of report sections: **English**. Keep numbers and technologies consistent across sections (see [README](../README.md)).

## Report Outline → Files → Owners

| Report Section | File | Owner | Milestone |
|---|---|---|---|
| Abstract, Keywords, **I. Introduction** | `00-introduction.md` | Nisa | M4 |
| **II. Feasibility Study** — A. Competitor Analysis, B. Technical, C. Financial, D. Legal & Regulation (KVKK, Land Registry, Commercial Real Estate, Advertising, Tax) | `01-feasibility.md` | Burak | M1 |
| **II. Plan** — E. Project Plan & Milestones, F. Resource Allocation, G. Risk Management, H. Communication Plan, I. Quality Assurance metrics | `02-project-plan.md` | Afra | M1 |
| **II. Process** — Kanban method, board, WIP limits, policies, cadences, flow metrics | `process-kanban.md` | Ferhat | M1 |
| **III. Requirements** — FR/NFR, MoSCoW, performance metrics, user requirements, stakeholders, RE process, user stories & scenarios, system boundaries | `03-requirements.md` | Nisa | M1 |
| Technology decision record | `04-tech-stack.md` | Furkan | M1 |
| **III. Diagrams** — Use Case diagrams + use case tables | `diagrams/use-case/` | Nisa | M2 |
| **III. Diagrams** — Class diagram / Object model tables | `diagrams/class/` | Furkan | M2 |
| **III. Diagrams** — Sequence diagrams | `diagrams/sequence/` | Burak & Furkan | M3 |
| **III. Diagrams** — State diagrams | `diagrams/state/` | Nisa | M3 |
| **J. Architectural Design** (layered, MVC, components) | `05-architecture.md` | Ferhat | M2 |
| **IV. Design** — B. API Design | `06-api-design.md` | Ferhat | M2 |
| **IV. Design** — A. Backend Overview, E. Database Design, F. Middleware | `07-backend-database.md` | Furkan | M4 |
| **IV. Design** — C. Frontend & UI Design (Figma screens) | `08-frontend-ui.md` | Afra & Nisa | M4 |
| **IV. Design** — G. Testing & Quality Assurance | `09-testing.md` | Burak | M4 |
| **IV. Design** — H. Deployment | `10-deployment.md` | Ferhat | M4 |
| **V. Appendices** — A. Meeting Information, B. Kanban Board & Flow Metrics | `meetings/`, `kanban-board/` | Ferhat | M4 |
| **VI. References** (IEEE style) | `references.md` | Everyone adds | — |

## Folders

- [`meetings/`](meetings/) — one file per meeting (`YYYY-MM-DD-meeting-NN.md`) + attendance screenshot
- [`diagrams/`](diagrams/) — UML diagrams (source + exported PNG)
- `kanban-board/` — weekly board screenshots & cumulative flow diagram (added every Sunday)
