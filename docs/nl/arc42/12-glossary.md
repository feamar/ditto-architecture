**Nederlands** · [English](../../en/arc42/12-glossary.md)

# 12. Begrippenlijst

Eén betekenis per term. Agents en mensen gebruiken deze termen alleen in deze betekenis. Een term die hier niet staat, wordt eerst toegevoegd voordat hij in de SSOT of in een besluit wordt gebruikt. Tussen haakjes staat de Engelse term.

**Aanname** (Assumption)  
Een overtuiging waar de SSOT op steunt en die niemand koos. Vastgelegd met wat haar onjuist zou maken, hoe dat zou blijken, hoeveel er breekt als ze onjuist is, en een terugvaloptie. Zie ADR-0037.

**ADR** (ADR)  
Architecture decision record: een genummerd bestand in docs/nl/adr dat één besluit vastlegt, met context en gevolgen.

**AI-afdeling** (AI department)  
Bij UWV de afdeling die de organisatie mandateert om de AI-inzet te kiezen en aan wetten en normen te toetsen. Ditto zelf spreekt van de organisatie.

**Architectuureigenaar** (Architecture owner)  
De Ditto-beheerder die beslist over de ADR's van deze repository en daarin als besluitnemer staat. Een rol in het beheer van Ditto, niet een rol die Ditto beschrijft (zie de README).

**Begrippenlijst** (Glossary)  
Deze lijst. Elke term heeft één betekenis; waar nodig noemt de lijst ook de woorden die je er niet voor gebruikt. Vervallen termen mogen niet in nieuwe tekst voorkomen.

**Beleid** (Policy)  
Wetgeving vertaald naar wat het Target System moet doen. De SSOT beschrijft beleid, geen wet.

**Besloten** (Decided)  
Status in de ledger voor gedrag dat een gemandateerd orgaan koos.

**Bestuurder** (Board member)  
De persoon met verantwoordelijkheid op bestuursniveau die beslist over juridisch risico. Mag dat overdragen aan een clusterleider. Zie ADR-0008.

**Blue/green** (Blue/green)  
Twee productieomgevingen. Blue draait de huidige versie, green de nieuwe. De load balancer schakelt ertussen.

**Bouwagent** (Build agent)  
Een AI-agent die code schrijft op basis van het plan en itereert tot elke test groen is.

**Bronnenrapport** (Source report)  
Een rapport bij elke pull request van een bouwagent: voor elk gedrag dat hij toevoegt of wijzigt, het nummer van het gedrag, de bronnen, de status in de ledger, en waar de bronnen elkaar tegenspreken. Zie ADR-0049.

**Canary** (Canary)  
Een nieuwe versie eerst aan een klein deel van productie uitleveren, scherp volgen, en terugschakelen als er iets mis is.

**Commissie** (Committee)  
Het gemandateerde orgaan van domeinexperts en beleidsmensen in een project. Beslist als eerste over wat het Target System moet doen. Zie ADR-0004.

**Contract** (Contract)  
Wat een stap in de levensloop binnenkrijgt, oplevert en garandeert. Methoden die aan het contract voldoen, zijn inwisselbaar. Zie ADR-0030.

**Ditto-beheerders** (Ditto maintainers)  
De mensen die Ditto zelf ontwikkelen: het proces, de open-sourcekern en deze architectuur. Alleen benoemd om ze te onderscheiden van een projectteam; Ditto beschrijft hun rollen niet. De architectuureigenaar is een van hen.

**Door AI ingevuld** (AI-filled)  
Status in de ledger voor een gat bij greenfield dat AI invulde omdat niemand besliste. Zie ADR-0009 en ADR-0011.

**DSL** (DSL)  
Domeinspecifieke taal waarin agents het gedrag uit de SSOT als scenario's schrijven. Een deterministische implementatie draait de scenario's als tests; mensen kunnen ze lezen. Zie ADR-0036.

**Enterprise Repo** (Enterprise Repo)  
De repository van UWV met regels voor veilig programmeren en codeerrichtlijnen: zo levert UWV, als organisatie, codeerregels.

**Escalatie** (Escalation)  
Een vraag waar een agent niet over mag beslissen (onduidelijke wet, juridisch risico) doorzetten naar de commissie of een bestuurder.

**Evaluatie** (Evaluation)  
Een release beoordelen tegen haar bedrijfsdoel en kwaliteitsdoelen. Voedt de gate voor wijzigen of uitfaseren. Zie ADR-0043.

**Externe I/O-laag** (External I/O layer)  
De laag tussen het Target System en de buitenwereld: vangt ontbrekende koppelingen op, biedt een test-API en simuleert externe systemen.

**Extractieharnas** (Extraction harness)  
De reverse-engineeringtool die gedrag uit legacycode haalt, zodat de intake er de SSOT mee kan opstellen.

**Foutgeval / randgeval** (Failure case / edge case)  
Wat een regel doet als de invoer fout of afwezig is (foutgeval), en aan de grenzen van de invoer (randgeval). Elke regel noemt beide, naast het normale geval.

**Functioneel ontwerp** (Functional design)  
Het ontwerp dat elk gedrag door de onderdelen van het Target System loopt. Het eindigt bij de gate voor het functioneel ontwerp, vóór het plan. Zie ADR-0041.

**Gedrag** (Behaviour)  
Eén genummerde gebruikersflow, achtergrondproces of bedrijfsregel in de SSOT, met contract, foutgevallen, randgevallen, bron en status in de ledger. Voorgesteld in ADR-0046.

**Gezaghebbende bron** (Authoritative source)  
Wie of wat over gedrag mag beslissen: de commissie, gemandateerde technische experts, of (als standaard) de legacycode. Zie ADR-0004.

**Go/no-go-gate** (Go/no-go gate)  
Een van vijf momenten waarop benoemde, gemandateerde mensen beslissen of een project verder mag: start; functioneel ontwerp af; naar acceptatie en implementatie; naar productie; wijzigen of uitfaseren. Zie ADR-0041.

**Goed genoeg** (Good enough)  
Gemandateerde domeinexperts kunnen het oude en het nieuwe systeem niet meer uit elkaar houden, en elk bewust verschil staat in de ledger. Zie ADR-0003.

**Greenfield** (Greenfield)  
Een nieuw systeem zonder legacycode om te extraheren.

**Grounded** (Grounded)  
De check, bij elke pull request vóór de merge, dat elk gedrag dat hij toevoegt of wijzigt gelabelde scenario's heeft die herleidbaar zijn tot code. Zie ADR-0014.

**Hardening** (Hardening)  
Tests betrouwbaar maken, bijvoorbeeld met fuzzing en mutatietesten.

**HLD / LLD** (HLD / LLD)  
High-level design (hoofdgebieden en overkoepelende keuzes) en low-level design (letterlijke implementatiekeuzes), uit het Rational Unified Process.

**Impactanalist** (Impact assessor)  
Iemand in de organisatie die weegt wat een wijziging in wet of beleid betekent voor systemen en werkwijzen. Neemt de stem van beleid over als de commissie er niet meer is.

**Incrementplan** (Increment plan)  
Het SSOT-document voor één increment: waar het voor is en welk gedrag het toevoegt of wijzigt. Afgeleid van het iteratieplan uit RUP. Voorgesteld in ADR-0046.

**Key-user** (Power user)  
Een gebruiker die als eerste hoort over wijzigingen die live gaan, en tijdens een canary fouten meldt.

**Ledger** (Ledger)  
Het deel van de SSOT dat elke regel herleidt tot het gezag dat haar koos. Ledgerregels worden vervangen, nooit overschreven.

**Legacysysteem** (Legacy system)  
Het bestaande systeem dat wordt vervangen, bijvoorbeeld IMF.

**Mandaat** (Mandate)  
Gezag dat de commissie overdraagt, bijvoorbeeld aan technische experts voor doorlopend beheer. Vastgelegd in de ledger.

**Menselijke terugvaloptie** (Human fallback)  
De garantie dat mensen na elke stap zonder AI verder kunnen, omdat elk artefact leesbaar en bruikbaar is voor mensen. Zie ADR-0044.

**MTTD / MTTR** (MTTD / MTTR)  
Mean time to detect / mean time to restore: de gemiddelde tijd om een productieprobleem op te merken / te herstellen.

**Open vraag** (Open question)  
Alles wat nog niet besloten is. Staat in de open wiki, nooit als vaststaand in de SSOT. Heeft een niveau (groot: kan de architectuur veranderen; middel: verandert gedrag; klein: een implementatiedetail), een status, en wie het antwoord nodig heeft.

**Open wiki** (Open wiki)  
De wiki van het project. Experts beantwoorden daar online vragen, als commentaar, en vormen mandaten. Het dashboard is deel van dezelfde wiki.

**Open-sourcekern** (Open-source core)  
Het Ditto-proces en de Claude Code-plugin, onder de MIT-licentie.

**Organisatie** (Organisation)  
De organisatie die Ditto gebruikt, zoals UWV. Regelt eenmalig, voor al haar Ditto-projecten: bestuurlijke steun, codeerregels, CI/CD, omgevingen en hardware. Kiest binnen de contracten van Ditto de AI-inzet, via wie ze daarvoor mandateert (bij UWV de AI-afdeling). Zie ADR-0029 en ADR-0040.

**OTAP** (OTAP)  
Ontwikkeling, Test, Acceptatie, Productie: de vier omgevingen.

**Parallelle run** (Parallel run)  
Het legacysysteem en het Target System naast elkaar laten draaien op productiedata terwijl gemandateerde experts ze vergelijken.

**Procesregel** (Process rule)  
Een vaste regel die elke sessie volgt, met wat haar afdwingt: een script, een persoon op een benoemd moment, of een bestand dat moet bestaan. Voorgesteld in ADR-0046.

**Projectteam** (Project team)  
De mensen die bijdragen aan een project dat Ditto gebruikt, zoals de herbouw van IMF. Ditto beschrijft hun rollen. Niet te verwarren met de Ditto-beheerders.

**RUP** (RUP)  
Rational Unified Process. De documentatiestandaard van Ditto voor de SSOT en het technisch ontwerp is ervan afgeleid. Zie ADR-0045.

**Scaffold** (Scaffold)  
De manier waarop een project dat toegang heeft tot deze architectuur, zichzelf in één keer opzet: de documentenset van de SSOT, de ledger, de begrippenlijst, de open wiki, de checks en de instructies voor agents. Zie ADR-0051.

**Scenario** (Scenario)  
Gedrag dat een agent in een DSL schreef, gelabeld met het nummer van het gedrag. De testimplementatie draait het. Zie ADR-0036.

**Scenario-agent** (Scenario agent)  
De agent die het gedrag uit de SSOT als scenario's in een DSL schrijft. Zie ADR-0036.

**Snapshot** (Snapshot)  
Een bevroren kopie van een volledig groene codebase: het enige dat CI/CD mag uitleveren.

**SSOT** (SSOT)  
Single source of truth: de ene plek waar het bedoelde gedrag beschreven staat, en waaruit al het andere wordt afgeleid.

**SSOT-health checks** (SSOT health checks)  
De checks die elke pull request die de SSOT wijzigt in CI moet doorstaan, samen met een review in een verse sessie, voordat hij wordt gemerged: geldige spec, geen verboden woorden, volledige regels, niets onbeslists als vaststaand, geen verborgen aannames, valkuilen met vindplaats en datum, elke regel noemt zijn bron. Zie ADR-0037.

**Standaard** (Defaulted)  
Status in de ledger voor gedrag dat niemand koos: de legacycode blijft staan. Nooit vastgelegd als besloten.

**Structuurcheck van het plan** (Plan structure check)  
De check dat het plan geen kringafhankelijkheden heeft, niet afhangt van iets dat ontbreekt, en voor elk gedrag in de SSOT een werkpakket heeft. Zie ADR-0039.

**Target System** (Target System)  
Het systeem dat een project met Ditto bouwt of herbouwt, zoals het nieuwe IMF. Met hoofdletters geschreven, als naam van een ding. Niet Ditto zelf, en niet het legacysysteem dat het vervangt.

**Tasktracker** (Task tracker)  
Het systeem waarmee een organisatie taken bijhoudt, zoals Jira of de issues van een GitHub-repository. Ditto schrijft er geen voor. Zie ADR-0050.

**Testimplementatie** (Test implementation)  
De deterministische code achter een DSL die scenario's als tests draait: dezelfde scenario's draaien altijd als dezelfde tests. Zie ADR-0036.

**Uitfaseren** (Phase-out)  
Een vervangen legacysysteem uitzetten na een gatebesluit, met de gebruikers geïnformeerd en data, code en geëxtraheerd gedrag gearchiveerd. Zie ADR-0042.

**Valid-spec-check** (Valid-spec check)  
Een van de SSOT-health checks, bij elke pull request: geen tegenstrijdigheden, geen dubbelzinnigheid, elke term in de begrippenlijst, geen onopgeloste valkuilen. Zie ADR-0002.

**Validatie door experts** (Expert validation)  
Gebruikers en domeinexperts die elk opgeleverd item valideren; hun bevestigingen gaan de ledger in en terug de SSOT in. Zie ADR-0047.

**Valkuil** (Foot gun)  
Een formulering, regel of tool die het ene lijkt en het andere doet. Vastgelegd met vindplaats en de datum van de laatste controle. Moet zijn opgelost voordat een SSOT-wijziging wordt gemerged.

**Verschil** (Difference)  
Een plek waar geëxtraheerd legacygedrag afwijkt van de functionele spec of de wet.

**Verse sessie** (Fresh session)  
Een agentsessie die de wijziging die ze controleert niet zelf maakte. Checks draaien in een verse sessie of als script. Zie ADR-0038.

**Vervangen** (Superseded)  
Een ledgerregel die door een nieuwer besluit is vervangen. Beide blijven zichtbaar.

**Visie** (Vision)  
Het SSOT-document dat het hele systeem beschrijft: probleem, gebruikers, functies, randvoorwaarden en kwaliteitsniveaus. Afgeleid van de Vision uit RUP. Voorgesteld in ADR-0046.

**Voorbeeld** (Example)  
Een verzonnen opbrengst van een deel van het proces, zoals een dashboard, gelabeld als voorbeeld. Het laat één manier zien om aan het contract van een stap te voldoen, geen voorgeschreven formaat. Zie ADR-0052.

**Werkeenheid** (Work unit)  
Een deel van een werkpakket, klein genoeg voor één LLD en voor de context van een LLM. Zie ADR-0019 en ADR-0046.

**Werkpakket** (Work package)  
Een deel van het werk in het plan. Elk werkpakket doorloopt scenario's, een HLD, een LLD per werkeenheid en het bouwen. Onafhankelijke werkpakketten worden parallel gebouwd. Zie ADR-0019.

## Vervallen termen

Niet gebruiken in nieuwe tekst.

**Spec checker** (Spec checker)  
Vervangen door de health checks in CI.

**Hardening agent** (Hardening agent)  
Vervangen door de Grounded-check en de SSOT-health checks (ADR-0037).

**Zelfverbeterend (van de SSOT)** (Self-improving)  
Vervangen door SSOT-health checks: de checks weigeren slechte wijzigingen; ze verbeteren de spec niet.

**AI-divisie** (AI division)  
Vervangen door AI-afdeling.

**Testgenerator** (Test generator)  
Vervangen door scenario-agent en testimplementatie: agents schrijven de tests, als scenario's in een DSL.

**Teamlid** (Team member)  
Dubbelzinnig. Gebruik lid van het projectteam of Ditto-beheerder.

**Het systeem** (The system)  
Dubbelzinnig. Gebruik Target System, legacysysteem of Ditto.

**Herbouwd systeem** (Rebuilt system)  
Gebruik Target System.

**Health checker** (Health checker)  
Geen container. De health checks draaien in CI bij elke pull request.

**UWV-laag** (UWV layer)  
Gebruik organisatie.

**McHarnas** (McHarnas)  
Een tijdelijke naam. Gebruik extractieharnas.

**Issuesysteem** (Issue tracker)  
Gebruik tasktracker.
