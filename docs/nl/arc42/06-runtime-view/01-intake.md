**Nederlands** · [English](../../../en/arc42/06-runtime-view/01-intake.md)

# Intake

Een legacysysteem of een greenfieldidee omzetten in een eerste versie van de SSOT.

## Contract

**Gaat erin**

- Legacy: broncode en de spec en documentatie die er zijn.
- Greenfield: een idee en de gebruikers ervan.

**Komt eruit**

- Een concept-SSOT.
- Legacy: geëxtraheerd gedrag voor de verschilanalyse.

**Moet daarna waar zijn**

- Elke geëxtraheerde regel noemt de plek in de legacycode waar ze vandaan komt.
- Elke greenfieldregel noemt het besluit, het prototype of de AI-invulling waar ze vandaan komt; gaten zijn gemarkeerd als door AI ingevuld.

## Wie

Het team achter het reverse-engineeringharnas (McKinsey met engineers en bedrijfsexperts); bij greenfield gebruikers die op prototypes reageren.

## AI-inzet

AI MAG gedrag extraheren en de SSOT als concept opstellen. Elke geëxtraheerde regel noemt zijn bron. Daarbinnen kiest de organisatie welke AI, als die er al is, wordt ingezet ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Huidige methoden (inwisselbaar)

- Legacy: een extractieharnas dat de legacycode reverse-engineert.
- Greenfield: een ideeënkader, scherper gemaakt met snelle prototypes.

## Besluiten

[ADR-0001](../../adr/0001-ssot-is-the-hub.md), [ADR-0011](../../adr/0011-greenfield-ai-fills-gaps-iterate.md), [ADR-0035](../../adr/0035-difference-analysis.md)
