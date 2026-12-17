---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0015-design-and-code-follow-the-enterprise-repo.md)

# ADR-0015: Ontwerp en code volgen de Enterprise Repo

## Context en probleemstelling

Reviewers zullen zoeken naar standaarden voor veilig programmeren.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Technisch ontwerp, plan en code MOETEN de regels voor veilig programmeren en de codeerrichtlijnen volgen uit de Enterprise Repo, die de organisatie levert.

### Gevolgen

* Beveiligingsstandaarden worden één keer voor de organisatie vastgesteld en in elk project toegepast.

### Bevestiging

Statische analyse in CI toetst code aan de regels uit de Enterprise Repo.

## Meer informatie

Gerelateerd: [ADR-0029](0029-three-layers.md)
