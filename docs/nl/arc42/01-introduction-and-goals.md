**Nederlands** · [English](../../en/arc42/01-introduction-and-goals.md)

# 1. Inleiding en doelen

Ditto is een AI-gedreven raamwerk voor de ontwikkelcyclus, om legacysystemen bij grote publieke organisaties zoals UWV te vervangen en om nieuwe systemen te bouwen. Het voegt enterprise-mogelijkheden toe aan reverse engineering en herbouw: een single source of truth die domeinexperts kunnen lezen, een ledger van elk besluit, harde gates, veilige releases en volledige transparantie.

## Doelen

1. **Legacysystemen vervangen zonder formeel bewijs.** Systemen zoals IMF op OpenVMS kunnen niet bewezen gelijk zijn aan een herbouw. Ditto vervangt bewijs door verantwoording ([ADR-0003](../adr/0003-accountability-instead-of-proof.md)).
2. **Het resultaat makkelijk aanpasbaar maken.** Gedrag staat in de SSOT, dus het Target System aanpassen betekent een leesbare spec aanpassen.
3. **Besluiten zichtbaar maken als knelpunt, niet code.** Nu AI de code schrijft, bepalen de besluiten van de organisatie het tempo. Ditto maakt dat zichtbaar en oplosbaar.
4. **De keuze van AI aan de organisatie laten.** Ditto beschrijft wat elke stap moet opleveren en wat AI niet mag; de organisatie kiest de AI-inzet die past bij doel en planning ([ADR-0040](../adr/0040-the-organisation-chooses-the-ai-use-within-ditto-s-contracts.md)).
5. **Voor iedereen te reviewen zijn.** Interne en externe reviewers, en in principe elke burger, kunnen nagaan dat Ditto voldoet aan de eisen die het publiek aan een publieke organisatie mag stellen.

## Kwaliteitsdoelen

| Prioriteit | Kwaliteitsdoel | Betekenis |
|---|---|---|
| 1 | Verantwoording | Elk gedrag is herleidbaar tot iemand die het mocht kiezen. UWV kan zich geen publieke misser met AI veroorloven, dus verantwoording gaat voor snelheid. |
| 2 | Transparantie | Proces en product zijn meetbaar en open in te zien. |
| 3 | Veilig veranderen | Releases dragen zo min mogelijk risico en zijn in één handeling terug te draaien. |
| 4 | Aanpasbaarheid | De methoden van elke stap zijn inwisselbaar naarmate de techniek voortschrijdt. |
| 5 | Continuïteit zonder AI | Mensen kunnen na elke stap met de hand verder, omdat elk document zonder AI leesbaar is. |

Zie [hoofdstuk 10](10-quality-requirements.md) voor hoe elk doel wordt gemeten.

## Belanghebbenden

| Wie | Verwacht |
|---|---|
| Reviewers, binnen en buiten UWV | Een formele architectuur die ze kunnen toetsen |
| Domeinexperts en beleidsmensen (de commissie) | Een soepele manier om te beslissen, in losse minuten |
| Technische experts | Ontwerpen die ze kunnen controleren, en een systeem dat ze kunnen draaien en onderhouden |
| Bestuur | Een benoemd aanspreekpunt voor juridisch risico |
| Nieuwe leden van een projectteam | Ditto goed genoeg begrijpen om binnen een dag bij te dragen aan een project dat het gebruikt |
| Projectteams en hun AI | Een proces dat ze kunnen volgen zonder te gissen |
| Het publiek (later) | Bewijs dat een publieke organisatie verantwoord met AI omgaat |
