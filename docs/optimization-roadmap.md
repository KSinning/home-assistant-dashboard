# Prioriteret implementeringsplan for Home Assistant

Plan af 5. december 2026. Evidens og verificerede versioner fremgår af [systemauditten](system-audit.md). Arbejde mod den aktive installation kræver særskilt godkendelse pr. fase. Ændringer i eksempelrepoet kan gennemgås offline som selvstændige patches.

## Prioritering

Effekt og evidenssikkerhed er estimeret på en skala fra 1 til 5. Effekt 5 dækker risiko for væsentlig driftsforstyrrelse eller skade. Evidenssikkerhed 5 kræver direkte konfigurationsbevis eller reproduktion. Risiko er risikoen ved at indføre ændringen på dens mål, fra 1 for ren observation til 5 for betydelig påvirkning af aktuatorer, netværk eller platform. Indsats angives i omtrentlige arbejdstimer ekskl. observationsperioder. Prioriteten kombinerer konsekvens, aktiv relevans, evidens, afhængigheder og risiko. Eksempelpunkt 05 er en P1-betingelse for at anvende vandingen.

| Rang | Prioritet | Omfang | Ændring | Effekt | Evidens | Indsats | Risiko |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| 01 | P1 | Aktiv | Gør frostvagten robust ved genstart og sensortab | 5 | 5 | 5–9 t | 2 |
| 02 | P1 | Aktiv | Verificér gendannelse og styr Core-/OS-opdateringer | 5 | 4 | 4–8 t | 3 |
| 03 | P2 | Aktiv | Genopret Matter-forbindelsen og adskil bridgeudfald | 4 | 5 | 4–10 t | 3 |
| 04 | P2 | Aktiv | Begræns rettighederne for AI- og netværksadgang | 4 | 5 | 3–6 t | 3 |
| 05 | P1 | Eksempel | Giv vandingsventilen selvstændige lukkegarantier | 5 | 5 | 6–12 t | 4 |
| 06 | P2 | Aktiv | Valider fugtdata og simulér bedre ventilationsråd | 4 | 5 | 5–9 t | 2 |
| 07 | P2 | Aktiv | Gør rum- og Godnat-scripts entydige og afgrænsede | 4 | 5 | 4–7 t | 2 |
| 08 | P2 | Aktiv og eksempel | Afstem lyskilder efter nedetid og manuelle overrides | 4 | 5 | 5–9 t | 2 |
| 09 | P2 | Aktiv | Tilføj driftsrapport og mål Recorder før optimering | 4 | 4 | 4–8 t | 1 |
| 10 | P2 | Aktiv | Afstem netimport, pris og separate energimålere | 4 | 4 | 4–8 t | 2 |
| 11 | P3 | Aktiv | Simulér tarifstyret opladning med frist og fallback | 3 | 3 | 6–12 t | 1 i simulation, 4 ved styring |
| 12 | P3 | Eksempel | Saml robotklipperens beslutning og genafstemning | 3 | 5 | 4–8 t | 3 |
| 13 | P2 | Eksempel | Indfør robust, tilgængelig klimastyring i dashboardet | 4 | 5 | 5–10 t | 2 |
| 14 | P3 | Eksempel | Valider vejr-, pris-, shell- og REST-afhængigheder | 3 | 5 | 5–9 t | 2 |
| 15 | P3 | Eksempel | Ret installationsstier og tilføj offline-kontrakttest | 3 | 5 | 4–7 t | 1 |

## Implementering og accept

### 01 · Frostvagt

**Byg.** Bevar den eksisterende varslingsgrænse og de fungerende kilder som udgangspunkt. Gør evaluering fælles for inputændringer, opstart efter at kilderne er klar og et lavfrekvent eftersyn. Registrer første observerede gyldige lave tidspunkt pr. kritisk input i en persistent helper. Genafstem kun bevaret varighed, når data og hændelsesforløb støtter den. Ved usikker dækning efter nedetid gives et særskilt varsel om allerede lav temperatur eller manglende data. Valider alder, endelig numerisk værdi og plausibilitet pr. kilde. Et deduplikeret varsel per kilde og en separat sensorfejl og recovery giver plads til parallelle hændelser. Vælg først hysterese og timeout efter målt støj og rapporteringsmønster.

**Accept.** Render og afspil fiktive fixtures for valid lav temperatur, 29/30 minutter, genstart med udløbet deadline, stabil lav ved opstart, sensorfejl, genopretning, og to kilder med alarm samtidigt. Ved én fejlet mobilbesked oprettes fortsat en stabil persistent notifikation. Den observerende fase har nul kommandoer til varmeudstyr. **Afhænger af** private kilde-ID'er, temperaturattributter og rapporteringsintervaller. **Tilbageførsel.** Gendan den gemte alarmkonfiguration, fjern kun de tilføjede helpers, og behold varsling under tilbagerulningen. [Triggeradfærd](https://www.home-assistant.io/docs/automation/trigger/) · [Input Datetime](https://www.home-assistant.io/integrations/input_datetime/) · [Persistent Notification](https://www.home-assistant.io/integrations/persistent_notification/)

### 02 · Backup og opdateringer

**Byg.** Dokumentér backupdestinationer, retention, dækkede apps og krypteringsnøglens placering offline. Mål gendannelsestid på en isoleret værtskopi, hvor integrationer med skriveadgang til fysiske enheder er koblet fra. Sæt foreløbige mål til højst 24 timers konfigurationstab og højst 2 timers gendannelsestid, og godkend dem ud fra restoretesten. Skift først den eksisterende automatik efter godkendelse. Brug varsling om tilgængelig version og installationsvindue med bekræftet version, backup og separat postkontrol for Core og OS. Brug en enkelt ændring ad gangen og aftalt vej for hastende sikkerhedsrettelser.

**Accept.** En backup fra den eksterne destination kan dekrypteres og gendannes i isolation. Version, dashboards, godkendt konfiguration og udvalgte kritiske poster læses efter gendannelse. Simulér fejlet backup, en opdatering, der bliver stående som igangværende, og et mislykket smoke-check, som alle blokerer næste trin. Bekræft relevante OS-udgivelser per platform. **Afhænger af** adgang til backupindstillinger, isoleret testvært og lokal gendannelsesvej. **Tilbageførsel.** Gendan forrige vedligeholdelsespolitik fra eksport og brug platformens dokumenterede restore-vej med seneste kendte gode backup ved opdateringsfejl. [Backup](https://www.home-assistant.io/integrations/backup/) · [Update](https://www.home-assistant.io/integrations/update/) · [Core-udgivelsesnoter](https://www.home-assistant.io/blog/categories/release-notes/)

### 03 · Matter og bridgeforbindelser

**Byg.** Kortlæg de tre berørte enheders transport, Thread-border-router, HA-netinterface og forventede IPv6-ruter. Undersøg mDNS/multicast, VLAN-policy og routeændringer ét lag ad gangen. Sammenhold per-device observationer med Matter-loggen og skil Hue-enhedernes tilgængelighed ud. Sammenlign gatewayfirmware, kanaloverlap, routere, batteri og tabte rapporter over mindst en uge, før en Zigbee-ændring vurderes. Mål MQTT LWT/birth, relevant retained-data og rapporteringsfrekvens passivt. Overvej ESPHome Bluetooth-proxy først, hvis faktiske BLE-endpoints mangler dækning. ZHA/Zigbee2MQTT er muligheder ved en konkret bridgebegrænsning og verificeret koordinatorsupport.

**Accept.** Se stabil status pr. Matter-enhed i syv døgn og ingen gentagne routefejl til de afprøvede peers. Læs tilstandsændringer ved almindelig brug og kontrollér efter en særskilt godkendt vedligeholdelseshændelse. Optæl udfald pr. enhed og skeln mellem netværk og forventede offline-enheder. **Afhænger af** godkendt netværksindsigt og et privat diagram. **Tilbageførsel.** Rul sidste enkeltændring i netværkskonfiguration tilbage. Bevar fabric, node-ID'er og eksisterende bridges. Kræv separat backup og plan før genparring, kanal- eller firmwareændring. Det tidligere upstream-opslag om en server, der ikke starter, har en anden fejlprofil end denne kørende server. [Matter](https://www.home-assistant.io/integrations/matter/) · [Thread](https://www.home-assistant.io/integrations/thread/) · [Upstream-tracker](https://github.com/home-assistant/core/issues/185752) · [ZHA](https://www.home-assistant.io/integrations/zha/) · [Zigbee2MQTT](https://www.zigbee2mqtt.io/guide/installation/) · [Bluetooth Proxy](https://esphome.io/components/bluetooth_proxy/)

### 04 · Adgang med mindst mulige rettigheder

**Byg.** Gennemgå faktiske brugere, OAuth-forbindelser, toolsets, Assist-eksponering, private netveje og appopdateringer. Begræns almindelige AI-sessioner til nødvendige entiteter og funktioner. Den officielle Home Assistant-adminværktøjspakke samler læsning og ændring, så brug en særskilt, tidsbegrænset administrativ forbindelse til audit, hvis nødvendige læsninger ikke kan isoleres. Hold dør-, varme- og øvrige aktuatorer uden for almindelig eksponering, når de ikke indgår i en konkret godkendt funktion. Overvej Tailscale-opdatering med lokal adgang til rådighed. Kontrollér MQTT-brugere og broker-adgang ud fra de faktiske klienters behov.

**Accept.** Gennemse værktøjskataloger for begge roller. Kontrollér med isolerede testentiteter, at normalrollen har den tilsigtede adgang, og gennemgå vedligeholdelseslogin og lokal vej tilbage. Bekræft, at automatiske rapporter ikke behøver admin- eller skriveadgang. **Afhænger af** ejeradgang, alternativ lokal loginvej og separat ændringsgodkendelse. **Tilbageførsel.** Gendan tidligere toolset- eller adgangsindstilling lokalt ved tab af legitim adgang, og tilbagekald den midlertidige administrationsadgang efter brug. [MCP-toolsets](https://www.home-assistant.io/integrations/mcp_server/) · [MQTT](https://www.home-assistant.io/integrations/mqtt/) · [Tailscale-app](https://github.com/hassio-addons/app-tailscale/releases/tag/v0.31.1)

### 05 · Vanding med uafhængig lukning

**Byg.** Før planlagt og manuel vanding gennem én valideret anmodning. Gem en absolut stopfrist før åbning, og kræv en lokal tidsbegrænsning i ventil/controller, hvis den kan blive stående åben uden HA. En separat vagt lukker ved deadline og afstemmer efter genstart, efter reload og ved ændring af ventiltilstand. Ugyldig, forældet eller ufuldstændig vejrinformation giver ingen åbning. Et selvstændigt stop har forrang og kan gentages. Verificér lukket tilstand eller afgiv alarm ved manglende kvittering. Brug ét udtrykkeligt udfald for vandet, sprunget over eller afvist. Tilstanden i dashboardet hentes fra samme beslutning, inklusive 0 som gyldig tærskel.

**Accept.** Fixtures dækker åben ventil ved opstart, stop efter HA-udfald, lukkehandling der fejler, manuelt stop under automatisk kørsel, nedbrudt vejrfeed og to samtidige åbneanmodninger. Fysisk test af maksimal åbningstid kræver godkendelse, en isoleret testventil og dokumenteret uafhængig lukning. **Afhænger af** faktisk ventiladfærd, verificeret tilbagemelding og punkt 14. **Tilbageførsel.** Stop automatisk åbning, luk og verificér fysisk ventil, og behold lokal tidsbegrænsning og selvstændig lukkevagt. [Eksisterende vanding](../config/automations.yaml#L637-L691) · [Home Assistant scriptblokke](https://www.home-assistant.io/docs/automation/building-blocks/)

### 06 · Sensorvalidering og ventilationsråd

**Byg.** Bekræft fysisk placering og stabilisering før relativ kalibrering. Match fire temperatur/RH-par og brug stabile fælles 5–30 minuttersvinduer over mindst 24 timer med mindst 12 pålidelige fælles observationer. Brug medianreferencer for temperatur og vanddamptryk og rapportér residualspredning. Beregn damptryk fra hver kildes RH og rå temperatur, beregn korrigeret temperatur særskilt og udled korrigeret RH og g/m³. Bevar rå sensorer og vis korrigerede hjælpesensorer separat. For ventilationsbeslutningen sammenlignes inde-/udedugpunkt eller fugtforhold i g/kg tør luft ved kendt eller rimeligt estimeret tryk. Overfladekondens kræver også overfladetemperatur eller en dokumenteret margin. Simulér hysterese, genstart, rapporteringsalder, frostmargen og et dagligt notifikationsloft før afprøvning.

**Accept.** Før/efter-tabellen viser bias, spredning, enheder, antal observationer og stabilitet. To ugers skyggelog bruger én sammenhængende friskheds- og varighedsregel på både tids- og målegrene. Ingen råd ved ens dampindhold eller ugyldige data. Vurder faktiske råd med brugeren, herunder vindue, regn og kulde. En varmepumpe, affugter eller ventilator styres kun efter en separat beslutning, med dokumenteret driftsområde, COP, effekt af ventilation og bevaret frostbeskyttelse. **Afhænger af** fysisk måleprotokol og punkt 01. **Tilbageførsel.** Frakobl de nye råd og henvisninger til korrigerede sensorer. Behold rå målinger og forrige gennemgåede notifikationsregel. [Template](https://www.home-assistant.io/integrations/template/) · [Recorder](https://www.home-assistant.io/integrations/recorder/)

### 07 · Rum- og Godnat-scripts

**Byg.** Bevar de eksisterende entry points og tillad særskilt `turn_on` og `turn_off` med scriptfelter for mål og hensigt. Behold legacy-toggle ved behov, men serialisér allerede eksisterende kald på samme mål med en afgrænset kø og læs tilstand, når kaldet behandles. Filtrér domæne, mål og tilgængelighed. Eksponér et separat, effektfrit preview-resultat til test og dashboardets feedback. Afgræns Godnat-kommandoen til verificerede grupper eller labels og giv Adaptive Lighting-steppet og bilens statuscheck særskilt fejlhåndtering. Låsestatus har tre forskellige udfald for låst, åbent og uverificeret. Statuschecket er læsende.

**Accept.** Dobbelttryk, to rum med fælles mål, tom inputliste, delvis utilgængelighed, en Adaptive Lighting-fejl og afviste servicekald har dokumenterede udfald. Genafspil gemte kaldere med fiktive entiteter. Bekræft at gentaget, eksplicit sluk er idempotent, og at udelamper og natlys følger den aftalte prioritet. **Afhænger af** mål- og caller-inventar og konfliktafgrænsning i punkt 08. **Tilbageførsel.** Gendan script-ID'ernes gamle sequence og det tidligere dashboard-kald, og kassér ventende overrides. [Scripts og felter](https://www.home-assistant.io/integrations/script/) · [Kørselstilstande](https://www.home-assistant.io/docs/automation/modes/)

### 08 · Tidsplaner og manuelle overrides

**Byg.** Indfør én beslutningsregel pr. fælles målgruppe, med trigger-ID'er for sol, tidsgrænser, opstart, genetableret tilgængelighed og override-udløb. Brug eksplicit manuel prioritet, gyldighed og slukpolitik. Beregn ønsket tilstand ud fra den aktuelle tidsperiode efter nedetid, og send kun en nødvendig kommando. Indfør ensartet semantik for udelys og stikkets dagplan, hvor det giver mening. I eksemplet samles de to madlavningsgrene, og scenen må kun ændre lys, der stadig ligger under dens ejerskab. Ferieplanens trukne tidspunkt gemmes én gang, med et eksplicit sidste køretidspunkt. Brug en native Schedule-helper til en enkel ugeplan; solvinduer bliver i automationslogikken.

**Accept.** Fixtures dækker vinter og sommer, solnedgang på begge sider af slukgrænsen, manuel ændring med genstart, DST, offline mål og gentagne triggers. Overlapmatricen udvider scener og grupper før den sammenligner mål, tidsvinduer og handlinger. Trace viser vinderregel og begrundelse. **Afhænger af** aftalt lysprioritet, grupper og punkt 07. **Tilbageførsel.** Gendan det tidligere sæt regler samlet, og nulstil kun overrides indført af denne ændring. [Kørselstilstande](https://www.home-assistant.io/docs/automation/modes/) · [Schedule](https://www.home-assistant.io/integrations/schedule/) · [Eksemplets madlavningsregler](../config/automations.yaml#L3-L71)

### 09 · Observabilitet og Recorder

**Byg.** Saml en ugentlig privat driftsoversigt for reparationsstatus, kritiske utilgængelige eller forældede enheder per integration, backupalder, udestående opdateringer og afvigende traces. Brug en liste over kritiske enheder eller labels. Skeln mellem forventet `unknown`, utilgængelighed og manglende måling. Begynd med indsamling af en uges skrive-, disk- og rapporteringsbaseline, inklusive tjenester der poller, før Recorder-filtre, hyppighed eller database ændres. Brug lokale System Monitor-målinger, hvis de krævede metrikker mangler. Sæt eksplicitte IDs og målrettet `stored_traces` på fejludsatte regler. Diagnostikscriptet kan først køres offline på anonymiseret eksport, med aggregeret output og ingen logdump.

**Accept.** Fiktive fixtures dækker backupfejl, én enhed med mange endpoints, stabilt sovende sensor, manglende data og markeret recovery. En fejl giver ét signal, som ryddes ved recovery. Kritiske Energy- og klima-statistikker er fortsat dækket, og hostmålinger er registreret før eventuelle filtre. **Afhænger af** privat opbevaring, godkendte adgangsrettigheder i punkt 04 og aftalte SLA'er. **Tilbageførsel.** Slå rapport og eventuelle følgelarm fra, og gendan sidste Recorder-filtre fra backup ved regression. Afklar datahuller før filtrering, fordi genaktivering ikke gendanner mistede rå data. [Recorder](https://www.home-assistant.io/integrations/recorder/) · [System Monitor](https://www.home-assistant.io/integrations/systemmonitor/) · [Traces](https://www.home-assistant.io/docs/automation/troubleshooting/)

### 10 · Energi og regnskab

**Byg.** Bekræft målernes fysiske topologi pr. målepunkt og behold netimport og effekt som forskellige størrelser. Afklar målerreset, enhedskonvertering og korrekt `state_class` for hver kilde. Test DKK/kWh mod intervallets nettopris, nettarif, afgifter og moms i relevant kombination; en pris kan være gyldig under nul. Brug eksisterende kumulative målere først. For kun W-data kan Integral bruges efter valideret cadence og måling mod reference. Brug Utility Meter til gentagne perioder med afklaret reset, og tilføj enheder i Energy under den rigtige overordnede måler. Energy i 2026.12 kan hjælpe med at finde kandidater.

**Accept.** Afstem mindst syv hele døgn mod en uafhængig måler og undersøg manglende timer, reset, overlap og sommertid. Foreslået startkriterium er højst 2 % forskel i energi og særskilt forklaring på afvigelser i kr. Tilføjelse af en underforbruger ændrer ikke den registrerede netimport. **Afhænger af** målerdiagram, relevante prisfelter og brugerens tarifkilde. **Tilbageførsel.** Gendan de gemte Energy-præferencer og før nye statistikker ud af visningen, uden at slette historik. [Energy FAQ](https://www.home-assistant.io/docs/energy/faq/) · [Sensor metadata](https://contributors.home-assistant.io/core/entities/sensor/) · [Integral](https://www.home-assistant.io/integrations/integration/) · [Utility Meter](https://www.home-assistant.io/integrations/utility_meter/)

### 11 · Tarifplan for opladning

**Byg.** Gennemgå først, om den eksisterende community-planlægger og bil/lader har aktive regler. Ét system ejer i givet fald opladningen. Udarbejd et offline-script, der sorterer gyldige prisintervaller fra Nord Pool/totalprisen og vælger tilstrækkelig energi før afgang ud fra SOC, accepteret effekt og tab. Brug intervallernes faktiske start og slut i stedet for at antage 24 timer eller ens intervalbredde. Udarbejd en lokalt verificerbar nødplan begyndende senest ved sidste sikre starttidspunkt ved manglende priser, offline bil eller knap tidsmargin. En manuel start har dokumenteret prioritet. Hvis kun bilens ladeeffekt ses i korte perioder, afklar årsagen i stedet for at imputere nul.

**Accept.** Genafspil mindst 14 konstruerede og repræsentative døgn med 23/25 timer, delvise time-/kvarterprisfeeds, negative priser, offline data og for kort ladetid. Skyggekør i 14 døgn med en kontrafaktisk prissammenligning mod samme kWh og frist. Der tilskrives ingen besparelse, før målt forskel og uændret afgangssikkerhed er dokumenteret. **Afhænger af** punkt 10, afgangs/SOC-kontrakt og verificeret ejer af producentens ladeplan. **Tilbageførsel.** Fjern simulationsoutput eller gendan producentens egen plan og manuelle styring ved en senere godkendt pilot. [Nord Pool](https://www.home-assistant.io/integrations/nordpool/) · [Volvo](https://www.home-assistant.io/integrations/volvo/)

### 12 · Robotklipperens regnlogik

**Byg.** Saml morgen og søndag i ét rent beslutningsscript med forskellige trigger-ID'er og en bevidst strategi for forlængelse af en aktiv pause. Registrer separat `proposed`, `applied` og bekræftet status, plus ejerskab af de planer HA må ophæve. Preview grenen returnerer kun beslutningen. Gendan kun den plan, som HA med bekræftelse satte på pause, og afstem ved start eller genetableret tilgængelighed. Indbyg et loft på ventetid, og overlad ugyldig vejrinformation til klipperens egen regnhåndtering. Verificér servicefelter og vendor-roadmap før en integration overvejes.

**Accept.** Preview skriver ingen helpers, schedules eller aktuatortilstande. Fixtures dækker søndagsoverskrivning, ukendt regn/ET₀, fejl før og efter bekræftelse, trigger under nedetid og manuelt pauset plan. Test nul fysiske kald som standard. **Afhænger af** punkt 14 og en faktisk understøttet mower-API med statuslæsning. **Tilbageførsel.** Deaktivér HA-reglen og verificér den oprindelige native plan mod snapshot og ejerskab. [Eksemplets regnlogik](../config/automations.yaml#L735-L925) · [Scriptmode](https://www.home-assistant.io/docs/automation/modes/)

### 13 · Klimakort og mobile kontroller

**Byg.** Prøv et native Tile- eller Thermostat-kort med de understøttede climate-features i et separat eksempelview. Vurder Sections til mobil, og bevar det faste panel til den skærm, det passer til. Hvis det eget kort stadig giver værdi, bind min/max/trin til entiteten og verificér feature-flags og HVAC-mode før handling. Adskil målt temperatur og setpunkt. Annullér afventende drag eller debounce ved `pointercancel`, tabt capture, unmount eller entitetsskift. Knyt resultat og readback til den specifikke anmodning og entitet. Vis pending, afvisning og timeout, brug tilgængelige tastaturkontroller og lokal font med passende licens/attribution. Ingen automatiske gentagelser af uafklarede klimakommandoer.

**Accept.** Afprøv offline-fixtures for manglende/afvist svar, ændret entitet, to hurtige setpunkter, reduceret område, `unavailable` og pointerafbrydelse. Bekræft touch, tastatur, fokus, tilstandstekst, kontrast og størrelse på en mobil og panelstørrelse i en testvisning. **Afhænger af** målverificeret climate-action-schema og faktiske kortressourcer. **Tilbageførsel.** Tilbage til det tidligere view ved præsentationsfejl eller native klimakort ved risiko for ukorrekt styring. [Tile](https://www.home-assistant.io/dashboards/tile/) · [Kortfunktioner](https://www.home-assistant.io/dashboards/features/) · [Sections](https://www.home-assistant.io/dashboards/sections/)

### 14 · Eksterne datakontrakter

**Byg.** Vælg lokal regnmåler, hvor den findes, eller en dokumenteret API-vej med minimal polling. Genbrug det ene Open-Meteo-kald, bind felter til datostempler, og angiv friskhedsgrænser og gyldige intervaller. Adskil observeret regn fra forecast, så perioder ikke tælles dobbelt. Hvis Netatmo-scriptet beholdes, anvend en godkendt hemmelighedskilde, korrekt URL-encoding, status- og schema-tjek, exitkode, tidsgrænse, bounded retry med respekt for rate limit og sikker håndtering af refresh-token som specificeret af udbyderen. Del ikke credentialværdier via stdout. Vælg eksplicit prisnøgle og stop tom division i Tibber-eksemplet. Brug HA's dokumenterede `response_variable` til at skelne HTTP-status og nyttelast i skærmkommandoen, og bekræft effekt via enhedstilbagemelding, hvor tilgængelig. Kontrollér modelunderstøttelse før substitution med Shelly-integrationen.

**Accept.** HTTP-fixtures dækker 2xx, timeout, 401, 429, ugyldigt JSON, ændret dato, tomme priser, NaN, målerfriskhed og refresh-rotation. Ingen hemmeligheder i logoutput. Ingen automatisk vandings-/mowerhandling ved ukendt datagrundlag. Skærmkommando klassificerer forskellen på afsendt, accepteret og læst tilbage. **Afhænger af** aftalt datakilde, API-tilladelser og kontrakt for den aktuelle enhed. **Tilbageførsel.** Deaktivér den ændrede integration eller det afhængige automatiske flow og gendan en tidligere valideret feedkonfiguration. [Open-Meteo](https://open-meteo.com/en/docs) · [Netatmo OAuth](https://dev.netatmo.com/apidocumentation/oauth) · [Tibber](https://www.home-assistant.io/integrations/tibber/) · [RESTful Command](https://www.home-assistant.io/integrations/rest_command/) · [Command line](https://www.home-assistant.io/integrations/command_line/) · [Shelly](https://www.home-assistant.io/integrations/shelly/)

### 15 · Installationskontrakt og offline-test

**Byg.** Ret README og eksempeludsnit sammen. Fjern det uleverede include eller angiv det som modul med en leveret fixture, saml registrering af dashboardressourcer på én verificeret sti pr. installationsvej, og ret det manglende testbillede. Registrer understøttede community-versioner og bevare licens/attribution. En lille offline-kontrol skal gennemgå HA-tags, dublet-ID'er, asset-/include-/scene-referencer, markdown-stier og usikre pladsholdere. En separat test af konflikter sammenligner fælles mål og overlappende tids- og tilstandsbetingelser. Hold diagnoser lokale, læsende og fixture-baserede, og tilføj først en CI-workflow ved en konkret godkendelse.

**Accept.** Alle leverede tekstfiler har syntaktisk gyldig form. En ren installation med anonymiserede fixtures på Core 2026.12.0 kan bestå `ha core check`, og et browser-smoke kan indlæse testviewets ressourcer uden 404. Dry-run-tests dækker utilgængelig data og dobbelte kald uden netværksadgang. **Afhænger af** en isoleret komplet fixturekonfiguration og gældende licenser. **Tilbageførsel.** Revert den selvstændige eksempelcommit og behold den tidligere dokumenterede opskrift som reference. [HA-pakker](https://www.home-assistant.io/docs/configuration/packages/) · [Dokumentation om fejlsøgning](https://www.home-assistant.io/docs/configuration/troubleshooting/)

## Tekniske kontrakter til afprøvning

Den følgende skabelon illustrerer den testede validering i en læsende fixture. Tallene er testinput. I den senere konfiguration kommer plausibilitet og maksimal alder fra kildens aftalte kontrakt. Et gyldigt 5 °C-signal er ikke en krydsning under 5 °C.

```jinja
{% set temperature = raw | float(none) %}
{% set valid = temperature is number
               and minimum <= temperature <= maximum
               and 0 <= age_seconds <= maximum_age_seconds %}
{{ {'valid': valid, 'below_threshold': valid and temperature < threshold} }}
```

Skitsér et rent script for planberegning med felter for friskhed, tidsvindue, målværdi og override. Gem et standardiseret resultat i variablen `result`, fx `{'decision': 'defer', 'reason': 'stale_input'}`, og returnér det med `stop` og `response_variable: result`. Kald det fra handlingen med `response_variable`, og lad en separat, eksplicit godkendt aktuatordel acceptere kun valide resultater. Dette er egnet til punkterne 05, 07, 11 og 12. Under preview anvendes den rene del alene. Brug dokumenteret `queued` med afgrænset `max` til afhængige indgange, og undgå parallelle writes på samme mål. [Scriptblokke](https://www.home-assistant.io/docs/automation/building-blocks/) · [Scripts](https://www.home-assistant.io/integrations/script/) · [Kørselstilstande](https://www.home-assistant.io/docs/automation/modes/)

Til den private driftsrapport kan data indhentes via det eksisterende MCP-historikværktøj eller via den dokumenterede `recorder.get_statistics` med response variable i en godkendt Home Assistant-scriptkontekst. Brug enhedsspecifik cadence, eksplicit utilgængelighed og deduplikering. Brug native template-makroer, når samme validering har flere kaldere. Behold fælles hjælpeinput i ét dokumenteret modul, og bevar nuværende IDs under migration. [Recorder](https://www.home-assistant.io/integrations/recorder/#list-of-actions) · [Templating](https://www.home-assistant.io/docs/configuration/templating/)

## Faser og godkendelse

| Fase | Leverance og overgangskriterium |
| --- | --- |
| A · Driftsbeskyttelse | 01–04. Godkend omfang og lokal adgang. Saml private backups og baseline, afklar restore og prøv frostskygge. Undersøg Matter fra læsende observationer til én godkendt netændring ad gangen. Hold en tilgængelig vej tilbage gennem hele fasen. |
| B · Kontinuerlig drift | 06–10. Implementer først i isoleret miljø. Kør regel- og energireplay og indfør små, godkendte pilotsnit. Verificér med traces, tilstandslæsning og aftalt brugerfeedback. |
| C · Valgfri styring | 11 efter punkt 10. Udfør simulation og sammenlign samme kWh og afgangskrav. Beslut efter måleperioden, om en separat aktuatortest har tilstrækkelig værdi. |
| E · Eksempelrepo | 15 giver fixturegrundlag. 14 understøtter 05 og 12. Gennemgå 13 med separat view og mocks. Opgave 05 er en port for enhver brug af eksemplets ventilfunktion. Ingen eksempelfiler importeres på den aktive installation uden særskilt gennemgang. |

Før en godkendt live-ændring gemmes udgangstilstanden privat og de berørte IDs verificeres. Efter indgrebet kontrolleres traces, readback og aftalte indikatorer. Slutkriteriet er dokumenteret godkendt drift eller gennemført rollback. Det første godkendelsesvalg er fase A med frostvagt og gendannelsesprøve. [Verificeret rækkevidde og åbne målinger](system-audit.md#kontroller-og-konkrete-begrænsninger)
