[Nederlands](../../nl/adr/upcoming.md) · **English**

# Upcoming decisions

Decisions we know Ditto needs but have not written as ADRs yet. When one is written, it moves out of this list. Open ADRs (status proposed) are listed in the [index](README.md), not here.

Source: **session** = raised in an architecture session; **wiki** = mentioned in the earlier AI-generated wiki, to be confirmed; **proposed** = suggested while drafting, to be confirmed; **review** = raised in a review by a project team member, to be confirmed.

## Authority and the ledger

| Question | Source |
|---|---|
| Who is named as decision-maker, consulted and informed on each ADR | session |
| Who mandates the domain experts for the parallel run | session |
| Which parts of expert training belong to the organisation, and which to the project | session |

## SSOT and checks

| Question | Source |
|---|---|
| How the SSOT is stored, for example as RULE files with a search layer (the readable files stay the source, ADR-0044) | wiki |
| Where and how the ledger is stored, and how it stays append-only | proposed |
| Which DSLs rules are written in, and what a DSL must offer to generate tests from it | session |
| The language of the SSOT itself (Ditto's own documentation is Dutch and English, ADR-0048) | proposed |
| Forbidden words for each glossary term | session |
| How ADR-0046's document set maps onto UWV's existing document structure, checked inside UWV on a real project | session |

## Tests, design, plan and build

| Question | Source |
|---|---|
| The "trust stops": which steps wait for a person, and when a stop may be switched off | wiki |
| Whether Ditto defines phases. The review speaks of finishing "phase 2", which ADR-0041 now covers as the functional design gate | review |
| How an SSOT version is linked to the code and the release built from it | proposed |

## Release

| Question | Source |
|---|---|
| How the canary and blue/green end state is reconciled with a one-time cutover for all offices at once | review |
| Retention periods for archived legacy data, and how it stays readable | session |
| How long "no differences" must last in the parallel run | session |
| How a data migration (for example OpenVMS to Linux or Windows) is validated beyond the parallel run | session |
| How each simulator in the I/O layer is checked against the real system | session |

## Data, privacy and AI use

| Question | Source |
|---|---|
| Detailed criteria for each go/no-go gate | session |
| How misuse of agents is detected | session |
| How production data may be used in the parallel run and by AI agents, under the GDPR | proposed |
| How AI cost is governed, beyond the credits dashboard | session |

## Organisation and transparency

| Question | Source |
|---|---|
| Where exactly the line runs between the open-source core and the organisation | session |
| The full set of dashboard metrics | session |
| Which task states a connected task tracker shows, and when a task counts as done (ADR-0050) | proposed |
| Whether and how Ditto's AI use is registered in the public Algoritmeregister | proposed |
| How UWV tells the public about Ditto | session |
| How the organisation's law and norm checks plug in, if they become an extension | session |

## Getting started

| Question | Source |
|---|---|
| What form the scaffold takes: a template repository, a command in the Ditto plugin, instructions an agent follows, or a mix (ADR-0051). A proposed scaffold follows after the Christmas break, together with what it requires | session |
| Which outputs get an example after the dashboard, and in what form (ADR-0052) | session |
| Where the examples live, and whether the map links to them (ADR-0052) | proposed |
