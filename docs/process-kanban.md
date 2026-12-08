# Software Process: Kanban

> Report section: **II. Feasibility Study & Plan → Software Development Process**

## 1. Why Kanban?

Kanban is a lean method for managing knowledge work that focuses on **visualizing work, limiting work in progress (WIP), and optimizing the flow** of value from request to delivery. Unlike Scrum, Kanban does not prescribe fixed-length iterations, predefined roles, or a sprint commitment; it starts from the current process and improves it incrementally.

Kanban was selected for this project for the following reasons:

- **Short and fixed timeline.** The project spans roughly four weeks. Fixed two-week sprints would allow only two planning cycles, whereas continuous flow lets the team re-prioritize every week.
- **Mixed work types.** The project combines documentation (report sections, UML diagrams), design (Figma), and software development. These items vary greatly in size, which makes sprint-based estimation unreliable; Kanban handles heterogeneous work through flow.
- **Part-time student team.** Team members have varying availability because of other courses and exams. A pull-based system lets each member take new work when capacity becomes available instead of committing to a sprint scope in advance.
- **Transparency.** A single board linked to GitHub issues and pull requests gives every member and the instructor real-time visibility of the project status.

## 2. Scrum vs. Kanban

| Aspect | Scrum | Kanban (this project) |
|---|---|---|
| Cadence | Fixed-length sprints (1–4 weeks) | Continuous flow; weekly cadences for coordination |
| Planning | Sprint planning with a sprint commitment | Weekly **replenishment**: items are pulled into *Ready* on demand |
| Roles | Product Owner, Scrum Master, Development Team | No mandatory roles; optional **Service Request Manager** and **Service Delivery (Flow) Manager** |
| Change during iteration | Discouraged until the next sprint | Allowed at any time if WIP limits permit |
| Work limit | Sprint scope | **WIP limits** per column |
| Key metrics | Velocity, sprint burndown | **Lead time, cycle time, throughput, cumulative flow diagram (CFD)** |
| Board | Reset every sprint | Persistent board representing the whole workflow |
| Release | End of each sprint | Whenever an item satisfies the Definition of Done (merged to `main`) |

## 3. Kanban Principles and Practices Applied

### 3.1 Change Management Principles
1. **Start with what you do now.** The team's existing tools (GitHub, messaging groups) are kept; the board formalizes the current workflow.
2. **Agree to pursue incremental, evolutionary change.** Process changes are discussed in the weekly retrospective.
3. **Encourage acts of leadership at all levels.** Any member can flag a blocker or propose a policy change.

### 3.2 The Six Core Practices

| Practice | How it is applied |
|---|---|
| **Visualize the workflow** | GitHub Projects board with six columns; every task is a GitHub issue shown as a card with its owner, labels, and milestone. |
| **Limit work in progress** | Column WIP limits (Section 4). A member may have only one item *In Progress* at a time. |
| **Manage flow** | Blocked items are labeled `blocked` and discussed first in each standup; the board is reviewed from right to left to finish work before starting new work. |
| **Make policies explicit** | Column entry criteria, the Definition of Done, branch and commit conventions are documented in `CONTRIBUTING.md`. |
| **Implement feedback loops** | Replenishment, standup, delivery review, and retrospective cadences (Section 6); mandatory peer review on every pull request. |
| **Improve collaboratively, evolve experimentally** | Weekly flow metrics are compared in the retrospective, and at most one process change is tried per week. |

## 4. Kanban Board

The board is implemented with **GitHub Projects** and linked directly to issues and pull requests, so that a card moves automatically when its pull request is opened or merged.

```mermaid
flowchart LR
    A[Backlog] --> B[Ready]
    B --> C["In Progress<br/>WIP 5"]
    C --> D["Review<br/>WIP 3"]
    D --> E["Testing<br/>WIP 3"]
    E --> F[Done]
```

| Column | Meaning | Entry policy | WIP limit |
|---|---|---|---|
| **Backlog** | All identified work items | An issue exists with description and acceptance criteria | — |
| **Ready** | Items selected for the current week | Selected in replenishment, owner assigned, milestone set | — |
| **In Progress** | Work being actively done | Feature branch created | **5** (1 per member) |
| **Review** | Pull request awaiting peer review | PR opened and linked with `Closes #<issue>` | **3** |
| **Testing** | Verified by running the code / checking the document | At least one approval received | **3** |
| **Done** | Delivered | Definition of Done satisfied, PR merged into `main` | — |

### Classes of Service

| Class | Label | Policy |
|---|---|---|
| Expedite | `priority: must` + `blocked` | Handled immediately; may exceed WIP limit by one |
| Fixed date | Milestone due date | Pulled early enough to meet the milestone |
| Standard | `priority: must` / `priority: should` | First-in, first-out within priority |
| Intangible | `priority: could` | Pulled only when no standard work is ready |

### Definition of Done
- All acceptance criteria of the issue are met.
- The pull request is approved by at least one teammate.
- Automated tests pass (for code changes).
- Related documentation or report section is updated.
- The change is merged into `main`.

## 5. Roles

Kanban does not require specific roles; the team adopted the two optional roles of the Kanban Method in addition to the developers:

| Role | Member | Responsibility |
|---|---|---|
| **Service Delivery Manager (Flow Manager)** | Ferhat Baydır | Facilitates cadences, monitors flow and WIP limits, removes blockers, publishes weekly metrics. |
| **Service Request Manager** | Adile Nisa Güngör | Owns the requirements and backlog ordering, ensures items in *Ready* have clear acceptance criteria. |
| **Developers** | Burak Sartık, Furkan Çetin, Afra İnanç (and all members) | Pull work, implement, review each other's pull requests. |

## 6. Cadences (Feedback Loops)

| Meeting | When | Duration | Purpose |
|---|---|---|---|
| **Replenishment** | Monday 20:00 | 20 min | Select and order items from *Backlog* into *Ready*; confirm owners. |
| **Kanban Standup** | Thursday 20:00 | 10–15 min | Walk the board right-to-left, focus on blocked and aging items. |
| **Delivery Review** | Sunday 20:00 | 15 min | Demonstrate completed items, review flow metrics. |
| **Retrospective** | Sunday 20:00 (after review) | 15 min | Identify one process improvement for the next week. |

Meeting notes are stored in `docs/meetings/` and attendance records are attached to the report appendix.

## 7. Flow Metrics

| Metric | Definition | Source |
|---|---|---|
| **Lead time** | Time from issue creation to *Done* | Issue `created_at` → `closed_at` |
| **Cycle time** | Time from *In Progress* to *Done* | Board status change → PR merge |
| **Throughput** | Number of items completed per week | Closed issues per week |
| **WIP** | Number of items in *In Progress*, *Review*, *Testing* | Board snapshot |
| **Cumulative Flow Diagram** | Number of items per column over time | Weekly board snapshots |

Targets: average cycle time **≤ 3 days**, no item blocked for more than **48 hours**, zero WIP limit violations per week. Weekly board screenshots and the cumulative flow diagram are archived in `docs/kanban-board/`.

## 8. Tooling

| Purpose | Tool |
|---|---|
| Kanban board | GitHub Projects |
| Work items, milestones | GitHub Issues & Milestones |
| Version control, code review | Git, GitHub pull requests |
| Continuous integration | GitHub Actions |
| Communication | WhatsApp group, Microsoft Teams (meetings) |
| Design | Figma |
