[Nederlands](../../nl/arc42/01-introduction-and-goals.md) · **English**

# 1. Introduction and goals

Ditto is an AI-driven development lifecycle framework for replacing legacy systems at large public organisations such as UWV, and for building new ones. It adds enterprise capabilities to reverse engineering and rebuilding: a single source of truth that domain experts can read, a ledger of every decision, hard gates, safe releases and full transparency.

## Goals

1. **Replace legacy systems without formal proof.** Systems such as IMF on OpenVMS cannot be proven equal to a rebuild. Ditto replaces proof with accountability ([ADR-0003](../adr/0003-accountability-instead-of-proof.md)).
2. **Make the result easy to change.** Behaviour lives in the SSOT, so changing the Target System means changing a readable spec.
3. **Make decisions, not code, the visible bottleneck.** With AI writing the code, the organisation's decisions set the pace. Ditto makes that visible and solvable.
4. **Leave the choice of AI to the organisation.** Ditto describes what each step must achieve and what AI may not do; the organisation chooses the AI use that fits the goal and timelines ([ADR-0040](../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).
5. **Be reviewable by anyone.** Internal and external reviewers, and in principle every citizen, can check that Ditto meets the standards the public may demand of a public organisation.

## Quality goals

| Priority | Quality goal | Meaning |
|---|---|---|
| 1 | Accountability | Every behaviour traces to someone with the authority to choose it. UWV cannot afford a public failure with AI, so accountability comes before speed. |
| 2 | Transparency | Process and product are measurable and open to see. |
| 3 | Safe change | Releases carry as little risk as possible and can be undone in one move. |
| 4 | Changeability | Methods for each step can be swapped as technology advances. |
| 5 | Continuity without AI | People can carry on by hand after any step, because every document is readable without AI. |

See [section 10](10-quality-requirements.md) for how each goal is measured.

## Stakeholders

| Who | Expects |
|---|---|
| Reviewers, inside and outside UWV | A formal architecture they can check |
| Domain experts and policy people (the committee) | A frictionless way to decide, in spare minutes |
| Technical experts | Designs they can verify, and a system they can run and maintain |
| Board | A named point of accountability for legal risk |
| New project team members | To understand Ditto well enough to contribute to a project that uses it within a day |
| Project teams and their AI | A process they can follow without guessing |
| The public (later) | Evidence that a public organisation uses AI responsibly |
