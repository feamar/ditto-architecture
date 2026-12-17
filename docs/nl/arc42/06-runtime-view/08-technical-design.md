**Nederlands** · [English](../../../en/arc42/06-runtime-view/08-technical-design.md)

# Technisch ontwerp

Per werkpakket beschrijven hoe het wordt gebouwd: een HLD, daarna een LLD per werkeenheid, in stukken die een LLM kan overzien.

## Contract

**Gaat erin**

- Een werkpakket en de scenario's ervan.
- Regels voor veilig programmeren en codeerrichtlijnen uit de Enterprise Repo.

**Komt eruit**

- Een HLD voor het werkpakket.
- Een LLD voor elke werkeenheid.

**Moet daarna waar zijn**

- Ontwikkelaars controleren elk ontwerp.
- Elke werkeenheid past in de context van een LLM.

## Wie

Agents schrijven; ontwikkelaars controleren.

## AI-inzet

AI MAG het HLD en het LLD schrijven. Ontwikkelaars controleren ze. Daarbinnen kiest de organisatie welke AI, als die er al is, wordt ingezet ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Huidige methoden (inwisselbaar)

- HLD en LLD zoals in het Rational Unified Process.

## Nog open

- Hoe groot een werkeenheid mag zijn ([ADR-0018](../../adr/0018-size-of-domains-and-functions.md)).

## Besluiten

[ADR-0015](../../adr/0015-design-and-code-follow-the-enterprise-repo.md), [ADR-0018](../../adr/0018-size-of-domains-and-functions.md), [ADR-0046](../../adr/0046-the-ssot-s-document-set.md)
