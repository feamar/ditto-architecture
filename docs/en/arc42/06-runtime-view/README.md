[Nederlands](../../../nl/arc42/06-runtime-view/README.md) · **English**

# 6. Runtime view

Ditto is descriptive, not prescriptive (ADR-0030). Each step is defined by a contract: what comes in, what goes out, and what must be true afterwards. Each step also says what AI may and may not do in it; within that, the organisation chooses the AI use (ADR-0040). The methods listed are current choices; any approach that meets the contract may replace them.

- [Intake](01-intake.md): Turn a legacy system or a greenfield idea into a first draft of the SSOT.
- [Difference analysis](02-difference-analysis.md): Find where the legacy code behaves differently from what was intended.
- [Deciding](03-deciding.md): Settle anything that needs a decision quickly, on clear authority.
- [Single source of truth](04-ssot.md): Hold the intended behaviour in a form domain experts can read and agents can build from.
- [Functional design](05-functional-design.md): Walk every behaviour through the parts of the Target System, and close the design with the most important gate.
- [Plan](06-plan.md): Split the work into work packages, before any technical design.
- [Requirements and scenarios](07-requirements-and-scenarios.md): Per work package, write precise requirements as scenarios, and make them tests that can be trusted.
- [Technical design](08-technical-design.md): Per work package, describe how it will be built: an HLD, then an LLD per work unit, in pieces an LLM can hold.
- [Build](09-build.md): Per work package, build until every test is green, and merge only after the checks pass.
- [Release](10-release.md): Get an all-green code base into production with as little risk as possible, and an easy way back.
- [Expert validation](11-expert-validation.md): Have users and experts validate every delivered item, and bring what they confirm or correct back into the SSOT.
- [Transparency dashboard](12-dashboard.md): Make everything that happens in a Ditto project visible.
- [Monitor and evaluate](13-monitor-and-evaluate.md): Watch the Target System and the AI used around it in production, and judge the result against what it was for.
- [Phase out the legacy system](14-phase-out.md): Switch the replaced system off without losing what it did or why.
