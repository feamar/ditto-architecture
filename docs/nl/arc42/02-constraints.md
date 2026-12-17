**Nederlands** · [English](../../en/arc42/02-constraints.md)

# 2. Randvoorwaarden

| Randvoorwaarde | Gevolg |
|---|---|
| UWV is een publieke organisatie; iedereen mag het ter verantwoording roepen. | Alles is zo geschreven dat het van buitenaf te reviewen is. |
| UWV moet op elk moment zonder AI verder kunnen. | Elk artefact is leesbaar en bruikbaar voor mensen ([ADR-0044](../adr/0044-people-can-continue-without-ai.md)); de documentatie volgt een standaard die is afgeleid van RUP ([ADR-0045](../adr/0045-the-ssot-follows-a-documentation-standard-derived-from-rup.md)). |
| UWV kan zich geen publieke misser met AI veroorloven. | Veiligheid en verantwoording gaan voor snelheid. Bij twijfel stopt Ditto en vraagt het een mens. |
| De organisatie bepaalt welke AI-inzet aanvaardbaar is; bij UWV de AI-afdeling. | Ditto schrijft contracten voor, geen AI. Binnen de contracten kiest de organisatie per project de AI-inzet ([ADR-0040](../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)). |
| Legacysystemen leveren niet de analyses op die nodig zijn voor formeel bewijs van gelijkwaardigheid. | Verantwoording in plaats van bewijs ([ADR-0003](../adr/0003-accountability-instead-of-proof.md)). |
| Wetgeving bereikt een systeem alleen via beleid. | De SSOT beschrijft beleid, geen wet ([ADR-0006](../adr/0006-the-target-system-implements-policy-not-law.md)). |
| De organisatie toetst aan wetten en normen; bij UWV de AI-afdeling. | Ditto toetst niet diepgaand aan de wet ([ADR-0031](../adr/0031-boundaries-of-ditto.md)). |
| Pijplijnen, omgevingen en hardware vragen om bestuurlijke steun. | Die steun ligt bij de organisatie ([ADR-0029](../adr/0029-three-layers.md)). |
| Domeinexperts hebben weinig tijd. | Besluiten vallen asynchroon, in een open wiki ([ADR-0012](../adr/0012-decision-timebox-and-the-open-wiki.md)). |
| De kern van Ditto is open source onder de MIT-licentie. | Iedereen kan nagaan hoe Ditto werkt. |
| Deze repository wordt gelezen door mensen en door AI. | Ze moet dezelfde valid-spec-check doorstaan als een SSOT ([ADR-0032](../adr/0032-github-is-the-communication-layer.md)). |
