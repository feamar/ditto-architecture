**Nederlands** · [English](../../en/arc42/11-risks-and-technical-debt.md)

# 11. Risico's en technische schuld

## Open besluiten

| ADR | Wat open is |
|---|---|
| [0046](../adr/0046-the-ssot-s-document-set.md) | De documentenset van de SSOT (voorgesteld) |
| [0047](../adr/0047-experts-validate-every-delivered-item.md) | Experts valideren elk opgeleverd item (voorgesteld) |
| [0017](../adr/0017-hardening-depth-versus-iteration-time.md) | Diepte van hardening tegenover iteratietijd |
| [0018](../adr/0018-size-of-domains-and-functions.md) | Omvang van domeinen en functies |
| [0021](../adr/0021-plan-agent-instructions-on-parallel-pitfalls.md) | Instructies voor de planagent |
| [0026](../adr/0026-demo-releases-versus-production-releases.md) | Gates voor demo- en productiereleases |
| [0027](../adr/0027-canary-and-rollback-triggers.md) | Drempels voor rollback |
| [0028](../adr/0028-data-integrity-after-a-rollback.md) | Data-integriteit na een rollback (uitgesteld) |

## Risico's (voorgesteld, nog te reviewen)

| Risico | Beheersing |
|---|---|
| Besluiten duren langer dan bouwen, waardoor teams stilvallen | Timebox, open wiki, snelheid van besluiten op het dashboard |
| Zonder bestuurlijke steun duren omgevingen en hardware langer dan de herbouw | Bestuurlijke steun vanuit de organisatie |
| Standaard laten staan houdt fouten uit de legacy in leven | Standaard wordt apart van besloten vastgelegd en op het dashboard getoond |
| Onderdelen van parallelle agents passen niet op elkaar | Een mens controleert de opdeling; de tests dekken de naden |
| Een agent leest de SSOT verkeerd bij het schrijven van scenario's | Een onafhankelijke check van de scenario's tegen de SSOT; scenario's zijn leesbaar voor mensen |
| Een eerder gegenereerde wiki spreekt deze architectuur tegen | De wiki wordt opnieuw gegenereerd uit deze repository |
| Canary en blue/green zijn het eindbeeld, terwijl de eigen documentatie van een project koos voor een eenmalige overgang voor alle kantoren tegelijk | Nog af te stemmen; zie de komende besluiten |
