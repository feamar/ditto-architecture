---
status: proposed
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0027-canary-and-rollback-triggers.md)

# ADR-0027: Triggers voor canary en rollback

## Context en probleemstelling

Standaard DevOps: aan een paar gebruikers uitleveren, scherp volgen, in één handeling terugschakelen.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* Canary en blue/green zijn het eindbeeld. Een project MAG nog kiezen voor een eenmalige overgang; hoe die twee samengaan, is open.
* Key-users horen van wijzigingen voordat die live gaan.
* Een technische meting boven de drempel, of een fout gemeld door een key-user, MOET de load balancer terugschakelen naar blue.
* Een gemelde fout MOET ook een controle op data-integriteit starten en als fout terug naar de SSOT gaan.
* De drempels zijn nog te bepalen.

### Gevolgen

* Open: de drempels.

### Bevestiging

Wordt samen met het besluit bepaald.

## Meer informatie

Gerelateerd: [ADR-0028](0028-data-integrity-after-a-rollback.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md)
