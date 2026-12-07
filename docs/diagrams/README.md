# UML Diagrams

Diagrams are kept **as code** so they are versioned and reviewable in pull requests.

| Folder | Diagram | Owner | Count |
|---|---|---|---|
| `use-case/` | Use case diagrams + use case description tables | Nisa | 8 |
| `class/` | Class diagram + object model tables | Furkan | 1–2 |
| `sequence/` | Sequence diagrams | Burak & Furkan | 8 |
| `state/` | State diagrams | Nisa | 8 |

## The 8 core scenarios
1. Search for Properties
2. Save Properties to Favorites
3. Contact Property Agents (Messaging)
4. Provide Feedback on Listings
5. Moderate Listings and User Activity (Admin)
6. Create and Publish a New Listing (Agent)
7. Edit an Existing Property Listing (Agent)
8. Delete a Property Listing (Agent)

## Conventions
- Write diagrams in **Mermaid** (`.mmd`) or **PlantUML** (`.puml`). Both render on GitHub / VS Code extensions.
- Export each diagram to **PNG** with the same name for the report: `search-for-properties.mmd` → `search-for-properties.png`.
- File names: lowercase, dash-separated, matching the scenario name.
- Tools: [mermaid.live](https://mermaid.live), [PlantUML online](https://www.plantuml.com/plantuml), or draw.io (commit the `.drawio` file too).
