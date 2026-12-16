# Instructions for agents

You are reading the architecture of Ditto. It follows the arc42 outline; start at README.md. Project teams use agents like you to define the process they follow. Follow these rules.

1. **Decisions are in docs/adr.** Cite them by number (ADR-0004). Accepted ADRs are binding. Proposed ADRs are open: do not treat them as decided, and flag where your work depends on one.
2. **MUST, MUST NOT and MAY** in an ADR are instructions. Do not soften or reinterpret them.
3. **Use terms only as defined in docs/arc42/12-glossary.md.** If you need a term that is not there, stop and propose a glossary entry first.
4. **Never decide what this repository leaves open.** Surface it as a question. In particular, never decide what unclear law means or whether to accept a legal risk (ADR-0007, ADR-0008).
5. **Steps are contracts** (docs/arc42/06-runtime-view). You may propose any method that meets a step's contract; you may not weaken the contract.
6. **Superseded decisions stay visible.** When proposing a change, add a new ADR that supersedes the old one; do not rewrite an accepted ADR.
7. **Valid spec applies here too.** Before proposing a change, check it leaves no contradiction, no ambiguity and no undefined term (ADR-0002, ADR-0032).
