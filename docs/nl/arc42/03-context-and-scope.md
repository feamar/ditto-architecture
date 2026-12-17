**Nederlands** · [English](../../en/arc42/03-context-and-scope.md)

# 3. Context en scope

Open de [kaart](../../map/index.html#context) voor de klikbare versie (C4-niveau 1).

## Zakelijke context

| Partij | Rol in een project dat Ditto gebruikt |
|---|---|
| Domeinexperts en beleidsmensen (commissie) | Beslissen in de open wiki wat het Target System moet doen |
| Technische experts | Controleren ontwerpen; draaien het Target System; nemen op termijn, met mandaat, het stokje over |
| Bestuurder | Aanvaardt of verwerpt juridisch risico |
| Legacysysteem (bijv. IMF) | Bron van geëxtraheerd gedrag; de standaardbron |
| Target System | Wat een project met Ditto bouwt of herbouwt, en uitlevert |
| Organisatie | De organisatie die Ditto gebruikt, zoals UWV. Regelt bestuurlijke steun, codeerregels, CI/CD, OTAP-omgevingen en hardware; kiest de AI-inzet binnen de contracten van Ditto (bij UWV via de AI-afdeling); toetst aan wetten en normen |

## Drie lagen

| Laag | Bevat |
|---|---|
| Open-sourcekern | Het Ditto-proces en de Claude Code-plugin (MIT-licentie) |
| Organisatie | Wat de organisatie die Ditto gebruikt eenmalig regelt: bestuurlijke steun, codeerregels (bij UWV de Enterprise Repo), CI/CD, OTAP, hardware, productiemetingen, een dashboard over projecten heen, en wie de AI-inzet kiest |
| Project | Intake, SSOT en ledger, bouwen, release, het projectdashboard |

## Buiten scope

- Diepgaande toetsing aan wetten en normen (door de organisatie, bij UWV de AI-afdeling; mogelijke uitbreiding).
- Doorlooptijden van infrastructuur per project (de organisatie).
- Uitgesteld: data-integriteit na een rollback; hoe UWV het publiek over Ditto vertelt.

## Niet beschreven: de mensen die Ditto ontwikkelen

Ditto beschrijft de mensen die werken in een project dat het gebruikt: domeinexperts, technische experts, de bestuurder, het projectteam en de anderen hierboven. Het beschrijft niet de mensen die Ditto zelf ontwikkelen, de Ditto-beheerders, en ook niet de mensen die deze architectuur reviewen. Hoe Ditto wordt beheerd, is geen onderdeel van Ditto.

Deze repository heeft een eigen bestuur, dat geen deel is van de architectuur: de architectuureigenaar beslist over de ADR's (zie de README).

Zie [ADR-0029](../adr/0029-three-layers.md) en [ADR-0031](../adr/0031-boundaries-of-ditto.md).
