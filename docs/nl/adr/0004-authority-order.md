---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0004-authority-order.md)

# ADR-0004: Gezagsvolgorde

## Context en probleemstelling

Meerdere bronnen kunnen zeggen hoe het Target System zich moet gedragen: de legacycode, technische experts, domeinexperts en beleidsmakers, en de wet. Als ze het oneens zijn, heeft Ditto een vaste volgorde nodig.

## Overwogen opties

* De wet bovenaan de volgorde
* De nieuwste bron wint, op welk niveau ook
* Vaste volgorde: commissie, gemandateerde technische experts, legacycode

## Besluit

Gekozen optie: "Vaste volgorde: commissie, gemandateerde technische experts, legacycode", omdat het Target System voert beleid uit, geen wet, en een datum beslist alleen binnen hetzelfde niveau.

* De commissie van domeinexperts en beleidsmensen beslist als eerste.
* Technische experts beslissen als tweede, en alleen met een mandaat van de commissie (ADR-0005).
* De geëxtraheerde legacycode is de standaard als niemand beslist.
* Een gezaghebbende bron MAG haar eigen besluiten herzien, bijvoorbeeld als de wet verandert.
* Juridisch risico gaat naar een bestuurder (ADR-0008).
* Deze volgorde is het eindbeeld. In de eerste projecten is de geëxtraheerde legacycode leidend: de commissie beslist alleen over dode code, gaten en catalogus-waarden. Het oordeel van experts weegt zwaarder naarmate projecten volwassener worden (ADR-0047).

### Gevolgen

* Niemand neemt gezag; het wordt altijd overgedragen. Een datum telt alleen binnen hetzelfde niveau.

### Bevestiging

Een controle van de ledger laat zien dat het gezag achter elk besluit klopt met de volgorde.

## Meer informatie

Gerelateerd: [ADR-0005](0005-technical-experts-act-only-on-a-committee-mandate.md), [ADR-0006](0006-the-target-system-implements-policy-not-law.md), [ADR-0008](0008-legal-risk-escalates-to-a-board-member.md), [ADR-0010](0010-ledger-entries-are-superseded-never-overwritten.md), [ADR-0047](0047-experts-validate-every-delivered-item.md)
