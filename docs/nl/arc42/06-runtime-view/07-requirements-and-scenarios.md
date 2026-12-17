**Nederlands** · [English](../../../en/arc42/06-runtime-view/07-requirements-and-scenarios.md)

# Eisen en scenario's

Per werkpakket precieze eisen als scenario's schrijven, en er tests van maken die te vertrouwen zijn.

## Contract

**Gaat erin**

- Een werkpakket.
- Het gedrag ervan, uit een gemergde SSOT die zijn health checks doorstond.

**Komt eruit**

- Scenario's in een DSL, elk gelabeld met zijn gedrag.
- Geharde tests die ze draaien.

**Moet daarna waar zijn**

- Elk gedrag heeft scenario's voor het normale geval, foutgevallen en randgevallen.
- Een script of een verse sessie toetst de scenario's aan de SSOT.
- Dezelfde scenario's draaien altijd als dezelfde tests.
- Tests worden automatisch gehard.

## Wie

Een agent schrijft de scenario's; een deterministische implementatie draait ze; een script of verse sessie toetst ze aan de SSOT.

## AI-inzet

AI MAG de scenario's in de DSL schrijven. De implementatie die ze draait, is deterministisch. Daarbinnen kiest de organisatie welke AI, als die er al is, wordt ingezet ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Huidige methoden (inwisselbaar)

- Gedrags- en testgedreven scenario's in een DSL, zoals Gherkin, met een deterministische implementatie.
- Fuzzing en mutatietesten voor hardening.

## Nog open

- Hoe diep hardening gaat tegenover de iteratietijd ([ADR-0017](../../adr/0017-hardening-depth-versus-iteration-time.md)).

## Besluiten

[ADR-0014](../../adr/0014-grounded-no-rule-without-a-traced-test.md), [ADR-0017](../../adr/0017-hardening-depth-versus-iteration-time.md), [ADR-0036](../../adr/0036-agents-write-tests-in-a-dsl-a-deterministic-implementation-r.md), [ADR-0037](../../adr/0037-ssot-health-is-checked-before-tests-are-generated.md), [ADR-0038](../../adr/0038-checks-are-independent-and-proven.md)
