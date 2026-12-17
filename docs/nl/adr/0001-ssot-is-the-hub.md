---
status: accepted
date: 2026-12-16
decision-makers: architectuureigenaar
---
**Nederlands** · [English](../../en/adr/0001-ssot-is-the-hub.md)

# ADR-0001: De SSOT is de spil

## Context en probleemstelling

Een legacysysteem met AI herbouwen levert veel artefacten op: tests, ontwerpen, plannen, code. Als elk daarvan los kan veranderen, groeien ze uit elkaar en kan niemand meer zeggen wat het Target System moet doen.

## Overwogen opties

* Nog niet vastgelegd; er is maar één optie besproken.

## Besluit

* De single source of truth (SSOT) is de ene plek waar het bedoelde gedrag beschreven staat: gebruikersflows, achtergrondprocessen, bedrijfsregels, een begrippenlijst en de ledger.
* Tests, technisch ontwerp, plan en code MOETEN worden afgeleid uit de SSOT.
* Elke input (extractie, verschilanalyse, besluiten, fouten) MOET via de SSOT binnenkomen.
* Afgeleide artefacten MOGEN NIET worden aangepast om gedrag te veranderen; in plaats daarvan verandert de SSOT en worden de artefacten opnieuw afgeleid.

### Gevolgen

* Ditto is een spil, geen pijplijn. Reviewers kunnen op één plek nagaan wat het Target System moet doen.

### Bevestiging

Afgeleide bestanden veranderen alleen door opnieuw afleiden; reviews wijzen handmatige wijzigingen af die gedrag veranderen.

## Meer informatie

Gerelateerd: [ADR-0002](0002-every-ssot-change-passes-a-valid-spec-check.md), [ADR-0003](0003-accountability-instead-of-proof.md), [ADR-0033](0033-a-defect-in-the-product-is-a-defect-in-the-ssot.md)
