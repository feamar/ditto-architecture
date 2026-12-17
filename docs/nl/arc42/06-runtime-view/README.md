**Nederlands** · [English](../../../en/arc42/06-runtime-view/README.md)

# 6. Werking

Ditto is beschrijvend, niet voorschrijvend ([ADR-0030](../../adr/0030-ditto-is-descriptive-not-prescriptive.md)). Elke stap is vastgelegd als contract: wat erin gaat, wat eruit komt, en wat daarna waar moet zijn. Elke stap zegt ook wat AI er wel en niet mag; daarbinnen kiest de organisatie de AI-inzet ([ADR-0040](../../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)). De genoemde methoden zijn huidige keuzes; elke aanpak die aan het contract voldoet, mag ze vervangen.

- [Intake](01-intake.md): Een legacysysteem of een greenfieldidee omzetten in een eerste versie van de SSOT.
- [Verschilanalyse](02-difference-analysis.md): Vinden waar de legacycode zich anders gedraagt dan bedoeld.
- [Beslissen](03-deciding.md): Alles wat een besluit nodig heeft snel beslechten, op duidelijk gezag.
- [Single source of truth](04-ssot.md): Het bedoelde gedrag vastleggen in een vorm die domeinexperts kunnen lezen en waar agents op kunnen bouwen.
- [Functioneel ontwerp](05-functional-design.md): Elk gedrag door de onderdelen van het Target System lopen, en het ontwerp afsluiten met de belangrijkste gate.
- [Plan](06-plan.md): Het werk opdelen in werkpakketten, vóór enig technisch ontwerp.
- [Eisen en scenario's](07-requirements-and-scenarios.md): Per werkpakket precieze eisen als scenario's schrijven, en er tests van maken die te vertrouwen zijn.
- [Technisch ontwerp](08-technical-design.md): Per werkpakket beschrijven hoe het wordt gebouwd: een HLD, daarna een LLD per werkeenheid, in stukken die een LLM kan overzien.
- [Bouwen](09-build.md): Per werkpakket bouwen tot elke test groen is, en pas mergen als de checks geslaagd zijn.
- [Release](10-release.md): Een volledig groene codebase met zo min mogelijk risico in productie krijgen, met een eenvoudige weg terug.
- [Validatie door experts](11-expert-validation.md): Gebruikers en experts elk opgeleverd item laten valideren, en wat zij bevestigen of corrigeren terug de SSOT in brengen.
- [Transparantiedashboard](12-dashboard.md): Alles wat er in een Ditto-project gebeurt zichtbaar maken.
- [Monitoren en evalueren](13-monitor-and-evaluate.md): Het Target System en de AI eromheen in productie volgen, en het resultaat beoordelen tegen waar het voor was.
- [Het legacysysteem uitfaseren](14-phase-out.md): Het vervangen systeem uitzetten zonder te verliezen wat het deed of waarom.
