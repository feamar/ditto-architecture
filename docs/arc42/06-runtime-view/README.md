# 6. Runtime view

Ditto is descriptive, not prescriptive (ADR-0030). Each step is defined by a contract: what comes in, what goes out, and what must be true afterwards. Each step also says what AI may and may not do in it; within that, UWV’s AI department chooses the AI use (ADR-0040). The methods listed are current choices; any approach that meets the contract may replace them.

- [Intake](01-intake.md): Turn a legacy system or a greenfield idea into a first draft of the SSOT.
- [Difference analysis](02-difference-analysis.md): Find where the legacy code behaves differently from what was intended.
- [Deciding](03-deciding.md): Settle anything that needs a decision quickly, on clear authority.
- [Single source of truth](04-ssot.md): Hold the intended behaviour in a form domain experts can read and agents can build from.
- [Tests](05-tests.md): Turn every SSOT rule into tests that can be trusted, without an AI writing them.
- [Technical design](06-technical-design.md): Describe how the system will be built, in pieces an LLM can hold.
- [Plan and build](07-plan-and-build.md): Build the system from the design, in parallel where safe, until every test is green.
- [Release](08-release.md): Get an all-green code base into production with as little risk as possible, and an easy way back.
- [Transparency dashboard](09-dashboard.md): Make everything that happens in a Ditto project visible.
- [Monitor and evaluate](10-monitor-and-evaluate.md): Watch the system and the AI used around it in production, and judge the result against what it was for.
- [Phase out the legacy system](11-phase-out.md): Switch the replaced system off without losing what it did or why.
