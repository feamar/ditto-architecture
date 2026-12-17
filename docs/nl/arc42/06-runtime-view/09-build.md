**Nederlands** · [English](../../../en/arc42/06-runtime-view/09-build.md)

# Bouwen

Per werkpakket bouwen tot elke test groen is, en pas mergen als de checks geslaagd zijn.

## Contract

**Gaat erin**

- De scenario's, het HLD en het LLD van een werkpakket.
- De regels uit de Enterprise Repo.

**Komt eruit**

- Code die elke test in de O-, T- en A-omgeving doorstaat, gemerged naar main.

**Moet daarna waar zijn**

- Elke pull request doorstaat in CI de health checks, de scenariocheck en Grounded, en daarna een review in een verse sessie, voordat hij wordt gemerged.
- Elke pull request van een bouwagent heeft een bronnenrapport: voor elk gedrag dat hij toevoegt of wijzigt, de bronnen, de status in de ledger, en waar de bronnen elkaar tegenspreken ([ADR-0049](../../adr/0049-every-build-pull-request-carries-a-source-report.md)).
- Onafhankelijke werkpakketten worden parallel gebouwd.

## Wie

Bouwagents; CI; een verse sessie die de wijziging niet schreef.

## AI-inzet

AI MAG bouwen. Checks draaien in CI en in een verse sessie die de wijziging niet schreef. Daarbinnen kiest de organisatie welke AI, als die er al is, wordt ingezet ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Huidige methoden (inwisselbaar)

- Meerdere bouwagents die tegelijk aan onafhankelijke werkpakketten werken en itereren tot alles groen is.

## Besluiten

[ADR-0014](../../adr/0014-grounded-no-rule-without-a-traced-test.md), [ADR-0019](../../adr/0019-the-plan-enables-parallel-building.md), [ADR-0038](../../adr/0038-checks-are-independent-and-proven.md), [ADR-0049](../../adr/0049-every-build-pull-request-carries-a-source-report.md)
