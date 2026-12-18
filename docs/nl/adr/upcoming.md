**Nederlands** · [English](../../en/adr/upcoming.md)

# Komende besluiten

Besluiten waarvan we weten dat Ditto ze nodig heeft, maar die nog niet als ADR zijn geschreven. Zodra er een is geschreven, gaat hij van deze lijst af. Open ADR's (status voorgesteld) staan in de [index](README.md), niet hier.

Bron: **sessie** = genoemd in een architectuursessie; **wiki** = genoemd in de eerdere, door AI gegenereerde wiki, nog te bevestigen; **voorstel** = voorgesteld tijdens het schrijven, nog te bevestigen; **review** = genoemd in een review door een lid van een projectteam, nog te bevestigen.

## Gezag en de ledger

| Vraag | Bron |
|---|---|
| Wie bij elke ADR wordt genoemd als besluitnemer, geraadpleegde en geïnformeerde | sessie |
| Wie de domeinexperts mandateert voor de parallelle run | sessie |
| Welke delen van het inwerken van experts bij de organisatie horen, en welke bij het project | sessie |

## SSOT en checks

| Vraag | Bron |
|---|---|
| Hoe de SSOT wordt opgeslagen, bijvoorbeeld als RULE-bestanden met een zoeklaag (de leesbare bestanden blijven de bron, ADR-0044) | wiki |
| Waar en hoe de ledger wordt opgeslagen, en hoe hij alleen kan worden aangevuld | voorstel |
| In welke DSL's regels worden geschreven, en wat een DSL moet bieden om er tests uit te maken | sessie |
| De taal van de SSOT zelf (de eigen documentatie van Ditto is Nederlands en Engels, ADR-0048) | voorstel |
| Verboden woorden per term in de begrippenlijst | sessie |
| Hoe de documentenset van ADR-0046 aansluit op de bestaande documentstructuur van UWV, getoetst binnen UWV aan een echt project | sessie |

## Tests, ontwerp, plan en bouwen

| Vraag | Bron |
|---|---|
| De "vertrouwensstops": welke stappen op een mens wachten, en wanneer een stop uit mag | wiki |
| Of Ditto fasen definieert. De review spreekt over het afronden van "fase 2", wat ADR-0041 nu dekt als de gate voor het functioneel ontwerp | review |
| Hoe een SSOT-versie wordt gekoppeld aan de code en de release die eruit is gebouwd | voorstel |

## Release

| Vraag | Bron |
|---|---|
| Hoe het eindbeeld met canary en blue/green samengaat met een eenmalige overgang voor alle kantoren tegelijk | review |
| Bewaartermijnen voor gearchiveerde legacydata, en hoe die leesbaar blijft | sessie |
| Hoe lang "geen verschillen" moet duren in de parallelle run | sessie |
| Hoe een datamigratie (bijvoorbeeld van OpenVMS naar Linux of Windows) wordt gevalideerd naast de parallelle run | sessie |
| Hoe elke simulator in de I/O-laag wordt getoetst aan het echte systeem | sessie |

## Data, privacy en AI-inzet

| Vraag | Bron |
|---|---|
| Precieze criteria voor elke go/no-go-gate | sessie |
| Hoe misbruik van agents wordt opgemerkt | sessie |
| Hoe productiedata mag worden gebruikt in de parallelle run en door AI-agents, onder de AVG | voorstel |
| Hoe de kosten van AI worden bewaakt, naast het dashboard voor AI-tegoed | sessie |

## Organisatie en transparantie

| Vraag | Bron |
|---|---|
| Waar precies de grens ligt tussen de open-sourcekern en de organisatie | sessie |
| De volledige set metingen op het dashboard | sessie |
| Welke statussen een gekoppelde tasktracker toont, en wanneer een taak af is (ADR-0050) | voorstel |
| Of en hoe de AI-inzet van Ditto wordt geregistreerd in het openbare Algoritmeregister | voorstel |
| Hoe UWV het publiek over Ditto vertelt | sessie |
| Hoe de wet- en normtoetsing van de organisatie aansluit, als die een uitbreiding wordt | sessie |

## Aan de slag

| Vraag | Bron |
|---|---|
| Welke vorm de scaffold krijgt: een template-repository, een opdracht in de Ditto-plugin, instructies die een agent volgt, of een mix (ADR-0051). Na de kerstvakantie volgt een voorgestelde scaffold, samen met wat die vraagt | sessie |
| Welke opbrengsten na het dashboard een voorbeeld krijgen, en in welke vorm (ADR-0052) | sessie |
| Waar de voorbeelden staan, en of de kaart ernaar verwijst (ADR-0052) | voorstel |
