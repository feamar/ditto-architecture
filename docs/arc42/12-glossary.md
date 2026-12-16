# 12. Glossary

One meaning per term. Agents and people use these terms only in these meanings. A term not in this list must be added before it is used in the SSOT or in a decision.

**ADR**  
Architecture decision record. A numbered file in docs/adr that records one decision, its context and its consequences.

**AI-filled**  
Ledger status for a greenfield gap filled by AI because no person decided. See ADR-0009 and ADR-0011.

**Authoritative source**  
Anyone or anything allowed to decide behaviour: the committee, mandated technical experts, or (as default) the legacy code. See ADR-0004.

**Blue/green**  
Two production environments. Blue runs the current version, green the new one. The load balancer switches between them.

**Board member**  
The person with board-level accountability who decides on legal risk. May delegate to a cluster leader. See ADR-0008.

**Build agent**  
An AI agent that writes code from the plan and iterates until every test is green.

**Canary**  
Releasing a new version to a small part of production first, watching it, and switching back if anything is off.

**Committee**  
The mandated body of domain experts and policy people that decides first. See ADR-0004.

**Contract**  
What a lifecycle step takes in, gives out, and guarantees. Methods that meet the contract are pluggable. See ADR-0030.

**Decided**  
Ledger status for behaviour a mandated body chose.

**Defaulted**  
Ledger status for behaviour nobody chose: the legacy code stands. Never recorded as decided.

**Difference**  
A place where extracted legacy behaviour differs from the functional spec or the law.

**DSL**  
Domain-specific language in which SSOT rules are expressed. Tests are generated from it deterministically, and domain experts can read it.

**Enterprise Repo**  
UWV's repository of secure-coding rules and coding guidelines. Part of the UWV layer.

**Escalation**  
Sending a question an agent must not decide (unclear law, legal risk) to the committee or a board member.

**External I/O layer**  
The layer between the rebuilt system and the outside world: handles missing connections, offers a test API, and simulates external systems.

**Foot gun**  
A phrase or rule that can easily be read in a way that causes harm or error. Must be disambiguated in the SSOT.

**Good enough**  
Mandated domain experts can no longer tell the old and new system apart, and every deliberate difference is in the ledger. See ADR-0003.

**Greenfield**  
A new system with no legacy code to extract.

**Grounded**  
The rule that agents may not move forward unless every SSOT rule is expressed in a DSL and has generated tests. See ADR-0014.

**Hardening**  
Making tests trustworthy, for example with fuzzing and mutation testing.

**Hardening agent**  
The agent that checks every rule is implemented and that the implementation makes sense. Whether it is still needed beside deterministic tests is open (ADR-0016).

**HLD / LLD**  
High-level design (main areas and overall choices) and low-level design (literal implementation choices), from the Rational Unified Process.

**Impact assessor**  
A UWV person who weighs what a change in law or policy means for systems and procedures. Takes over the policy voice when the committee is gone.

**Ledger**  
The part of the SSOT that traces every rule to the authority that chose it. Entries are superseded, never overwritten.

**Legacy system**  
The existing system being replaced, for example IMF.

**Mandate**  
Authority handed down by the committee, for example to technical experts for continuous service. Recorded in the ledger.

**McHarnas**  
The reverse-engineering harness that extracts behaviour from legacy code.

**MTTD / MTTR**  
Mean time to detect / mean time to restore a production problem.

**Open wiki**  
Where issues needing a decision are posted and trained experts comment in spare minutes.

**Open-source core**  
The Ditto process and its Claude Code plugin, under the MIT licence.

**OTAP**  
Ontwikkeling, Test, Acceptatie, Productie: development, test, acceptance and production environments.

**Parallel run**  
Running legacy and rebuilt systems side by side on production data while mandated experts compare them.

**Policy**  
Law translated into what the system must do. The SSOT describes policy, not law.

**Power user**  
A user who is told about changes before they go live and reports bugs during a canary.

**Snapshot**  
A frozen copy of an all-green code base, the only thing CI/CD may release.

**SSOT**  
Single source of truth: the one place where intended behaviour is described, and from which everything is generated.

**Superseded**  
A ledger entry replaced by a newer decision. Both stay visible.

**UWV layer**  
What UWV sets up once for all projects: board sponsorship, Enterprise Repo, CI/CD, OTAP, hardware, production metrics.

**Valid-spec check**  
The check before every SSOT commit: no contradictions, no ambiguity, every term in the glossary, no unresolved foot guns. See ADR-0002.

**Test generator**  
The deterministic process that turns DSL rules in the SSOT into tests. No agent is involved. See ADR-0036.
