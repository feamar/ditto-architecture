[Nederlands](../../nl/arc42/02-constraints.md) · **English**

# 2. Constraints

| Constraint | Consequence |
|---|---|
| UWV is a public organisation; anyone may hold it to account. | Everything is written to be reviewable from outside. |
| UWV must be able to continue without AI at any point. | Every artifact is readable and usable by people ([ADR-0044](../adr/0044-people-can-continue-without-ai.md)); documentation follows a standard derived from RUP ([ADR-0045](../adr/0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md)). |
| UWV cannot afford a public failure with AI. | Safety and accountability come before speed. When in doubt, Ditto stops and asks a person. |
| The organisation decides which AI use is acceptable; at UWV, its AI department. | Ditto prescribes contracts, not AI. Within the contracts, the organisation chooses the AI use per project ([ADR-0040](../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)). |
| Legacy systems do not yield the analytics needed for formal proof of equivalence. | Accountability instead of proof ([ADR-0003](../adr/0003-accountability-instead-of-proof.md)). |
| Law reaches a system only through policy. | The SSOT describes policy, not law ([ADR-0006](../adr/0006-the-target-system-implements-policy-not-law.md)). |
| The organisation checks laws and norms; at UWV, its AI department. | Ditto does not check law in depth ([ADR-0031](../adr/0031-boundaries-of-ditto.md)). |
| Pipelines, environments and hardware need board support. | Board sponsorship sits with the organisation ([ADR-0029](../adr/0029-three-layers.md)). |
| Domain experts have little time. | Decisions happen asynchronously, in an open wiki ([ADR-0012](../adr/0012-decision-timebox-and-the-open-wiki.md)). |
| The Ditto core is open source under the MIT licence. | Anyone can inspect how Ditto works. |
| This repository is read by people and by AI. | It must pass the same valid-spec check as an SSOT ([ADR-0032](../adr/0032-github-is-the-communication-layer.md)). |
