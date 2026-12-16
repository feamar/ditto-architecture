# 2. Constraints

| Constraint | Consequence |
|---|---|
| UWV is a public organisation; anyone may hold it to account. | Everything is written to be reviewable from outside. |
| UWV cannot afford a public failure with AI. | Safety and accountability come before speed. When in doubt, Ditto stops and asks a person. |
| UWV's AI division judges all AI use against UWV's AI lifecycle: phases 0 to 7, four go/no-go gates, and accounting for every phase. | Ditto must pass that lifecycle and provide its evidence at every gate ([section 8](08-crosscutting-concepts.md#fit-with-uwvs-ai-lifecycle)). |
| Legacy systems do not yield the analytics needed for formal proof of equivalence. | Accountability instead of proof ([ADR-0003](../adr/0003-accountability-instead-of-proof.md)). |
| Law reaches a system only through policy. | The SSOT describes policy, not law ([ADR-0006](../adr/0006-the-system-implements-policy-not-law.md)). |
| UWV's AI division checks laws and norms. | Ditto does not check law in depth ([ADR-0031](../adr/0031-boundaries-of-ditto.md)). |
| Pipelines, environments and hardware need board support. | Board sponsorship sits in the UWV layer ([ADR-0029](../adr/0029-three-layers.md)). |
| Domain experts have little time. | Decisions happen asynchronously, in an open wiki ([ADR-0012](../adr/0012-decision-timebox-and-the-open-wiki.md)). |
| The Ditto core is open source under the MIT licence. | Anyone can inspect how Ditto works. |
| This repository is read by people and by AI. | It must pass the same valid-spec check as an SSOT ([ADR-0032](../adr/0032-github-is-the-communication-layer.md)). |
