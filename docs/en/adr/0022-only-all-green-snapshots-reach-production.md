---
status: accepted
date: 2026-12-16
decision-makers: architecture owner
---
[Nederlands](../../nl/adr/0022-only-all-green-snapshots-reach-production.md) · **English**

# ADR-0022: Only all-green snapshots reach production

## Context and Problem Statement

Pushing code and 'trying it in the street' makes production the test environment.

## Considered Options

* Not recorded yet; only one option was discussed.

## Decision Outcome

* A snapshot is made only after every test is green on the A environment.
* Only such snapshots MAY be picked up by CI/CD for production.

### Confirmation

CI/CD accepts only snapshots with a green A-environment run attached.

## More Information

Related: [ADR-0023](0023-release-flow.md)
