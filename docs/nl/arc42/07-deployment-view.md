**Nederlands** · [English](../../en/arc42/07-deployment-view.md)

# 7. Deployment

Open de [kaart](../../map/index.html#deployment) voor het diagram.

| Element | Rol |
|---|---|
| O-, T- en A-omgeving | Waar bouwagents itereren tot elke test groen is |
| CI/CD | Neemt alleen volledig groene snapshots van A; tagt ze; bouwt artefacten |
| Productie-doelserver | Draait het Target System voordat het ergens aan gekoppeld is |
| Externe I/O-laag | Vangt ontbrekende koppelingen op, biedt een test-API, simuleert externe systemen |
| Load balancer | Schakelt tussen blue (huidig) en green (nieuw); canary en blue/green zijn het eindbeeld |
| Legacysysteem | Draait mee tijdens de parallelle run |

Zie [ADR-0022](../adr/0022-only-all-green-snapshots-reach-production.md) tot en met [ADR-0028](../adr/0028-data-integrity-after-a-rollback.md).
