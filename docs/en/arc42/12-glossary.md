[Nederlands](../../nl/arc42/12-glossary.md) · **English**

# 12. Glossary

One meaning per term. Agents and people use these terms only in these meanings. A term not in this list must be added before it is used in the SSOT or in a decision.

**ADR**  
Architecture decision record. A numbered file in docs/adr that records one decision, its context and its consequences.

**AI department**  
At UWV, the department the organisation mandates to choose the AI use and to check laws and norms. Ditto itself speaks of the organisation.

**AI-filled**  
Ledger status for a greenfield gap filled by AI because no person decided. See ADR-0009 and ADR-0011.

**Architecture owner**  
The Ditto maintainer who decides on this repository's ADRs and is named as their decision-maker. A role in maintaining Ditto, not one Ditto describes (see the README).

**Assumption**  
A belief the SSOT depends on that nobody chose. Recorded with what would prove it wrong, how that would be detected, how much breaks if it is wrong, and a fallback. See ADR-0037.

**Authoritative source**  
Anyone or anything allowed to decide behaviour: the committee, mandated technical experts, or (as default) the legacy code. See ADR-0004.

**Behaviour**  
One numbered user flow, background process or business rule in the SSOT, with its contract, failure cases, edge cases, source and ledger status. Proposed in ADR-0046.

**Blue/green**  
Two production environments. Blue runs the current version, green the new one. The load balancer switches between them.

**Board member**  
The person with board-level accountability who decides on legal risk. May delegate to a cluster leader. See ADR-0008.

**Build agent**  
An AI agent that writes code from the plan and iterates until every test is green.

**Canary**  
Releasing a new version to a small part of production first, watching it, and switching back if anything is off.

**Committee**  
The mandated body of domain experts and policy people in a project. It decides first on what the Target System must do. See ADR-0004.

**Contract**  
What a lifecycle step takes in, gives out, and guarantees. Methods that meet the contract are pluggable. See ADR-0030.

**Decided**  
Ledger status for behaviour a mandated body chose.

**Defaulted**  
Ledger status for behaviour nobody chose: the legacy code stands. Never recorded as decided.

**Difference**  
A place where extracted legacy behaviour differs from the functional spec or the law.

**Ditto maintainers**  
The people who develop Ditto itself: its process, its open-source core and this architecture. Named only to tell them apart from a project team; Ditto does not describe their roles. The architecture owner is one of them.

**DSL**  
Domain-specific language in which agents write the SSOT's behaviours as scenarios. A deterministic implementation runs the scenarios as tests; people can read them. See ADR-0036.

**Enterprise Repo**  
UWV's repository of secure-coding rules and coding guidelines: how UWV, as the organisation, provides coding rules.

**Escalation**  
Sending a question an agent must not decide (unclear law, legal risk) to the committee or a board member.

**Evaluation**  
Judging a release against its business goal and quality goals. Feeds the change-or-phase-out gate. See ADR-0043.

**Example**  
A made-up output of part of the process, such as a dashboard, labelled as an example. It shows one way to meet a step's contract, not a required format. See ADR-0052.

**Expert validation**  
Users and domain experts validating every delivered item; their confirmations go into the ledger and back into the SSOT. See ADR-0047.

**External I/O layer**  
The layer between the Target System and the outside world: handles missing connections, offers a test API, and simulates external systems.

**Extraction harness**  
The reverse-engineering tool that extracts behaviour from legacy code, so the intake can draft the SSOT from it.

**Failure case / edge case**  
What a rule does when its input is wrong or unavailable (failure), and at the limits of its input (edge). Every rule states both, next to its normal case.

**Foot gun**  
A phrase, rule or tool that looks like one thing and does another. Recorded with where it lives and when it was last verified. Must be resolved before an SSOT change is merged.

**Fresh session**  
An agent session that did not make the change it checks. Checks run in a fresh session or as a script. See ADR-0038.

**Functional design**  
The design that walks every behaviour through the parts of the Target System. It ends at the functional design gate, before the plan. See ADR-0041.

**Glossary**  
This list. Every term has one meaning; where needed it also names the words not to use for it. Retired terms may not be used in new text.

**Go/no-go gate**  
One of five points where named, mandated people decide whether a project moves on: start; functional design complete; to acceptance and implementation; to production; change or phase out. See ADR-0041.

**Good enough**  
Mandated domain experts can no longer tell the old and new system apart, and every deliberate difference is in the ledger. See ADR-0003.

**Greenfield**  
A new system with no legacy code to extract.

**Grounded**  
The check, on every pull request before merge, that every behaviour it adds or changes has tagged scenarios that trace to code. See ADR-0014.

**Hardening**  
Making tests trustworthy, for example with fuzzing and mutation testing.

**HLD / LLD**  
High-level design (main areas and overall choices) and low-level design (literal implementation choices), from the Rational Unified Process.

**Human fallback**  
The guarantee that people can carry on without AI after any step, because every artifact is readable and usable by people. See ADR-0044.

**Impact assessor**  
A person in the organisation who weighs what a change in law or policy means for systems and procedures. Takes over the policy voice when the committee is gone.

**Increment plan**  
The SSOT document for one increment: what it is for and which behaviours it adds or changes. Derived from RUP's iteration plan. Proposed in ADR-0046.

**Ledger**  
The part of the SSOT that traces every rule to the authority that chose it. Entries are superseded, never overwritten.

**Legacy system**  
The existing system being replaced, for example IMF.

**Mandate**  
Authority handed down by the committee, for example to technical experts for continuous service. Recorded in the ledger.

**MTTD / MTTR**  
Mean time to detect / mean time to restore a production problem.

**Open question**  
Anything not yet decided. Lives in the open wiki, never in the SSOT as settled. Has a level (large: could change the architecture; medium: changes behaviour; small: an implementation detail), a state, and who needs the answer.

**Open wiki**  
The project's wiki. Experts answer questions there online, as comments, and form mandates. The dashboard is part of the same wiki.

**Open-source core**  
The Ditto process and its Claude Code plugin, under the MIT licence.

**Organisation**  
The organisation that adopts Ditto, such as UWV. It sets up once, for all its Ditto projects: board sponsorship, coding rules, CI/CD, environments and hardware. Within Ditto's contracts it chooses the AI use, through whoever it mandates for that (at UWV, the AI department). See ADR-0029 and ADR-0040.

**OTAP**  
Ontwikkeling, Test, Acceptatie, Productie: development, test, acceptance and production environments.

**Parallel run**  
Running the legacy system and the Target System side by side on production data while mandated experts compare them.

**Phase-out**  
Switching off a replaced legacy system after a gate decision, with users informed and data, code and extracted behaviour archived. See ADR-0042.

**Plan structure check**  
The check that the plan has no dependency cycles, no dependency on a missing item, and a work package for every SSOT behaviour. See ADR-0039.

**Policy**  
Law translated into what the Target System must do. The SSOT describes policy, not law.

**Power user**  
A user who is told about changes before they go live and reports bugs during a canary.

**Process rule**  
A standing rule that every session follows, naming what enforces it: a script, a person at a named moment, or a file that must exist. Proposed in ADR-0046.

**Project team**  
The people who contribute to a project that uses Ditto, such as the IMF rebuild. Ditto describes their roles. Not to be confused with the Ditto maintainers.

**RUP**  
Rational Unified Process. Ditto's documentation standard for the SSOT and the technical design is derived from it. See ADR-0045.

**Scaffold**  
The way a project that has access to this architecture sets itself up in one go: the SSOT's document set, the ledger, the glossary, the open wiki, the checks and the instructions for agents. See ADR-0051.

**Scenario**  
A behaviour written by an agent in a DSL, tagged with the behaviour's number. The test implementation runs it. See ADR-0036.

**Scenario agent**  
The agent that writes the SSOT's behaviours as scenarios in a DSL. See ADR-0036.

**Snapshot**  
A frozen copy of an all-green code base, the only thing CI/CD may release.

**Source report**  
A report that comes with every pull request from a build agent: for each behaviour it adds or changes, the behaviour's number, its sources, its ledger status, and where the sources contradict each other. See ADR-0049.

**SSOT**  
Single source of truth: the one place where intended behaviour is described, and from which everything is generated.

**SSOT health checks**  
The checks every pull request that changes the SSOT must pass in CI, together with a fresh-session review, before it is merged: valid spec, no forbidden words, complete rules, nothing undecided written as settled, no hidden assumptions, foot guns anchored and dated, every rule names its source. See ADR-0037.

**Superseded**  
A ledger entry replaced by a newer decision. Both stay visible.

**Target System**  
The system a project builds or rebuilds with Ditto, such as the new IMF. Written with capitals, as the name of a thing. Not Ditto itself, and not the legacy system it replaces.

**Task tracker**  
The system an organisation uses to track tasks, such as Jira or the issues of a GitHub repository. Ditto does not prescribe one. See ADR-0050.

**Test implementation**  
The deterministic code behind a DSL that runs scenarios as tests: the same scenarios always run as the same tests. See ADR-0036.

**Valid-spec check**  
One of the SSOT health checks, on every pull request: no contradictions, no ambiguity, every term in the glossary, no unresolved foot guns. See ADR-0002.

**Vision**  
The SSOT document that describes the whole system: problem, users, features, constraints and quality levels. Derived from RUP's Vision. Proposed in ADR-0046.

**Work package**  
A part of the work in the plan. Each goes through scenarios, an HLD, an LLD per work unit and building. Independent work packages are built in parallel. See ADR-0019.

**Work unit**  
A part of a work package small enough for one LLD and for an LLM's context. See ADR-0019 and ADR-0046.

## Retired terms

Not to be used in new text.

**Spec checker**  
Replaced by the health checks in CI.

**Hardening agent**  
Replaced by the Grounded check and the SSOT health checks (ADR-0037).

**Self-improving (of the SSOT)**  
Replaced by SSOT health checks: the checks refuse bad changes; they do not improve the spec.

**AI division**  
Replaced by AI department.

**Test generator**  
Replaced by scenario agent and test implementation: agents write the tests, as scenarios in a DSL.

**Team member**  
Ambiguous. Use project team member or Ditto maintainer.

**The system**  
Ambiguous. Use Target System, legacy system or Ditto.

**Rebuilt system**  
Use Target System.

**Health checker**  
Not a container. The health checks run in CI on every pull request.

**UWV layer**  
Use organisation.

**McHarnas**  
A placeholder name. Use extraction harness.

**Issue tracker**  
Use task tracker.
