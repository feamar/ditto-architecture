[Nederlands](../../nl/arc42/07-deployment-view.md) · **English**

# 7. Deployment view

Open the [map](../../map/index.html#deployment) for the diagram.

| Element | Role |
|---|---|
| O, T, A environments | Where build agents iterate until every test is green |
| CI/CD | Takes only all-green snapshots from A; tags them; builds artifacts |
| Target production server | Runs the Target System before it is connected to anything |
| External I/O layer | Handles missing connections, offers a test API, simulates external systems |
| Load balancer | Switches between blue (current) and green (new); canary and blue/green are the end state |
| Legacy system | Runs in parallel during the parallel run |

See [ADR-0022](../adr/0022-only-all-green-snapshots-reach-production.md) to [ADR-0028](../adr/0028-data-integrity-after-a-rollback.md).
