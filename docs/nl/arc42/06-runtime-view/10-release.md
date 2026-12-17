**Nederlands** · [English](../../../en/arc42/06-runtime-view/10-release.md)

# Release

Een volledig groene codebase met zo min mogelijk risico in productie krijgen, met een eenvoudige weg terug.

## Contract

**Gaat erin**

- Code die volledig groen is in de A-omgeving.

**Komt eruit**

- Een draaiend systeem.

**Moet daarna waar zijn**

- Alleen volledig groene snapshots gaan naar productie.
- Voordat het legacysysteem wordt uitgefaseerd, vinden gemandateerde experts gedurende een vaste periode geen verschillen.
- Elke overschreden drempel of fout van een key-user schakelt terug naar blue.

## Wie

CI/CD; gemandateerde domeinexperts; geïnformeerde key-users.

## AI-inzet

AI MAG GEEN go/no-go-besluit nemen. Mensen doen dat. Daarbinnen kiest de organisatie welke AI, als die er al is, wordt ingezet ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).

## Huidige methoden (inwisselbaar)

- Snapshot, releasetag, artefacten.
- Productie-doelserver achter een externe I/O-laag.
- Parallelle run op productiedata.
- Canary met blue/green, als eindbeeld.

## Nog open

- Mensen beslissen over de go/no-go-gates ([ADR-0041](../../adr/0041-go-no-go-gates.md)).
- Gates voor demo- en productiereleases ([ADR-0026](../../adr/0026-demo-releases-versus-production-releases.md)).
- Triggers en drempels voor rollback ([ADR-0027](../../adr/0027-canary-and-rollback-triggers.md)).
- Data-integriteit na een rollback ([ADR-0028](../../adr/0028-data-integrity-after-a-rollback.md)).
- Het eindbeeld met canary tegenover een eenmalige overgang voor alle kantoren tegelijk.

## Besluiten

[ADR-0022](../../adr/0022-only-all-green-snapshots-reach-production.md), [ADR-0023](../../adr/0023-release-flow.md), [ADR-0024](../../adr/0024-external-i-o-layer.md), [ADR-0025](../../adr/0025-parallel-run-gates-real-releases.md), [ADR-0026](../../adr/0026-demo-releases-versus-production-releases.md), [ADR-0027](../../adr/0027-canary-and-rollback-triggers.md), [ADR-0028](../../adr/0028-data-integrity-after-a-rollback.md)
