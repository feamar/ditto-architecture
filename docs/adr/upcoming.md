# Upcoming decisions

Decisions we know Ditto needs but have not written as ADRs yet. When one is written, it moves out of this list. Open ADRs (status proposed) are listed in the [index](README.md), not here.

Source: **session** = raised in an architecture session; **wiki** = mentioned in the earlier AI-generated wiki, to be confirmed; **proposed** = suggested while drafting, to be confirmed.

## Authority and the ledger

| Question | Source |
|---|---|
| Who is named as decision-maker, consulted and informed on each ADR | session |
| Who mandates the domain experts for the parallel run | session |
| Which parts of expert training belong to the UWV layer, and which to the project | session |

## SSOT and checks

| Question | Source |
|---|---|
| How the SSOT is stored, for example as RULE files with a search layer | wiki |
| Where and how the ledger is stored, and how it stays append-only | proposed |
| Which DSLs rules are written in, and what a DSL must offer to generate tests from it | session |
| The language of the SSOT and the glossary (Dutch for domain experts, English, or both) | proposed |
| Forbidden words for each glossary term | session |

## Tests, design, plan and build

| Question | Source |
|---|---|
| The "trust stops": which steps wait for a person, and when a stop may be switched off | wiki |
| The four phases of Ditto, if they hold | wiki |
| How an SSOT version is linked to the code and the release built from it | proposed |

## Release

| Question | Source |
|---|---|
| How the legacy system is phased out after replacement: decommissioning, informing users, archiving data | session |
| Checking the business goal after release | session |
| How long "no differences" must last in the parallel run | session |
| How a data migration (for example OpenVMS to Linux or Windows) is validated beyond the parallel run | session |
| How each simulator in the I/O layer is checked against the real system | session |

## Data, privacy and AI use

| Question | Source |
|---|---|
| Does UWV's AI lifecycle apply to Ditto once, as a way of working, or to every project? Ditto uses AI to build; the rebuilt system need not contain AI | session |
| Which Ditto evidence each go/no-go gate of the AI lifecycle needs | session |
| Misuse detection for the agents Ditto uses | proposed |
| How the AI models Ditto uses are procured and assessed | session |
| How production data may be used in the parallel run and by AI agents, under the GDPR | proposed |
| Which AI models are used, where they run, and who may see the data they process | proposed |
| How AI cost is governed, beyond the credits dashboard | session |

## Organisation and transparency

| Question | Source |
|---|---|
| Where exactly the line runs between the open-source core and the UWV layer | session |
| The full set of dashboard metrics | session |
| Whether and how Ditto's AI use is registered in the public Algoritmeregister | proposed |
| How UWV tells the public about Ditto | session |
| How the AI division's law and norm checks plug in, if they become an extension | session |
