# 5. Building block view

Open the [map](../map/index.html#containers) for the clickable C4 diagrams.

## Level 2: containers

| Container | Responsibility | Kind |
|---|---|---|
| McHarnas | Extracts behaviour from legacy code | Tool (harness) |
| Open wiki | Where experts settle issues and form mandates | Collaboration tool |
| Health checker | Runs the SSOT health checks before every commit, so tests are only generated from a healthy spec | Script or fresh-session agent |
| SSOT | Flows, processes, rules (in DSLs), glossary and the ledger | Store |
| Test generator | Turns DSL rules into tests, deterministically | Deterministic tool |
| Design and plan agents | Write HLD and LLD; split the plan into parallel parts | Agents, verified by people |
| Grounded check | Blocks work unless every rule is in a DSL and has generated tests | Check |
| Build agents | Build independent parts in parallel until every test is green | Agents |
| Dashboard | Shows everything measurable about a project | Tool |

Outside Ditto, in the UWV layer: Enterprise Repo, CI/CD, target server.

## Level 3: SSOT

User flows, background processes, business rules (expressed in DSLs), PRD-level drill-down with foot guns disambiguated, the glossary, and the ledger.

## Level 3: design and plan agents

The design agent writes HLD and LLD within the Enterprise Repo rules; developers verify them. The plan agent splits work into independent parts; a person verifies the split and the sign-off is a ledger entry.
