<!-- Kept identical to AGENTS.md. Change AGENTS.md and copy it here. -->

# Instructions for agents

You are reading the architecture of Ditto. It follows the arc42 outline; start at docs/en/README.md (English) or README.md (Dutch, the default). Project teams use agents like you to define the process they follow. Follow these rules.

1. **Decisions are in docs/en/adr** (English) and **docs/nl/adr** (Dutch); both say the same. Cite them by number (ADR-0004). Accepted ADRs are binding. Proposed ADRs are open: do not treat them as decided, and flag where your work depends on one.
2. **MUST, MUST NOT and MAY** in an ADR are instructions (in the Dutch ADRs: MOET, MAG NIET and MAG, or their plurals MOETEN, MOGEN NIET and MOGEN). Do not soften or reinterpret them.
3. **Use terms only as defined in docs/en/arc42/12-glossary.md** (Dutch: docs/nl/arc42/12-glossary.md). If you need a term that is not there, stop and propose a glossary entry first.
4. **Never decide what this repository leaves open.** Surface it as a question. In particular, never decide what unclear law means or whether to accept a legal risk (ADR-0007, ADR-0008).
5. **Steps are contracts** (docs/en/arc42/06-runtime-view). You may propose any method that meets a step's contract; you may not weaken the contract.
6. **Superseded decisions stay visible.** When proposing a change, add a new ADR that supersedes the old one; do not rewrite an accepted ADR.
7. **Valid spec applies here too.** Before proposing a change, check it leaves no contradiction, no ambiguity and no undefined term (ADR-0002, ADR-0032).

## When you work inside UWV

These tasks need information that is only available inside UWV. When you have it, do them and present the result to the architecture owner as a proposal. Do not mark any ADR accepted yourself.

1. **Map the SSOT's document set onto UWV's existing document structure** ([ADR-0046](docs/en/adr/0046-the-ssot-s-document-set.md)). Use a real project. For each document type in ADR-0046, name the UWV document or folder that plays its role, or say that none exists. Do not change UWV's structure: where it differs, propose how Ditto adapts while each document still states what it is for, what it is written from, what it holds and when it is ready.
2. **Check the list of upcoming decisions** ([docs/en/adr/upcoming.md](docs/en/adr/upcoming.md)) for any question the project you are working on can answer, and propose an answer with its source.
