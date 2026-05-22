# Processbeskrivning: AI-stött metodstöd för projektplanering

Denna processbeskrivning definierar hur det AI-stötta planeringsverktyget integreras i planeringsprocessen vid Uppsala universitet. Systemets primära uppgift är att fungera som ett **interaktivt metodstöd i realtid under workshoppar**, där projektets planering och specifikation växer fram successivt genom ett strukturerat samspel mellan mänskliga deltagare och AI:n.

---

## 1. Artefakternas livscykel och mognadsgrader

Projektplaneringen ses inte som ett enskilt dokument, utan som en projektion av ett nätverk av planeringsartefakter (mål, risker, intressenter, leveranser etc.). Varje enskild artefakt i detta nätverk genomgår en livscykel med definierade mognadsgrader.

### De 7 mognadsgraderna

| Mognadsgrad | Beskrivning | Triggas av |
| :--- | :--- | :--- |
| **1. Identifierad** | Artefakten har nämnts eller identifierats i diskussionen men är ännu inte detaljerad. | AI (via röstanalys) eller deltagare (manuellt). |
| **2. Under bearbetning** | Deltagarna arbetar aktivt med att formulera och detaljera artefakten. | Manuellt val under en workshop. |
| **3. AI-förslag** | AI:n har tagit fram ett konkret formuleringsförslag baserat på diskussionen eller projektdirektivet. | AI (efter analys av input/kontext). |
| **4. Workshopgranskad** | Deltagarna i workshoppen har granskat, modifierat och godkänt formuleringen på gruppnivå. | Konsensusbeslut i workshoppen. |
| **5. Bekräftad** | Projektledaren har formellt godkänt artefakten inom projektgruppen. | Projektledarens godkännande i systemet. |
| **6. Eskalerad till styrgrupp** | Artefakter som kräver beslut utanför projektgruppens mandat (t.ex. målkonflikter eller stora risker). | Eskaleringsregel eller projektledarbeslut. |
| **7. Fastställd** | Styrgruppen eller projektägaren har fattat formellt beslut om artefakten. Den blir en låst baslinje. | Styrgruppsbeslut (registrerat i systemet). |

### Mognadsgradsflöde (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> Identifierad : Diskussion/Input
    Identifierad --> Under_bearbetning : Arbete påbörjas
    Identifierad --> AI_förslag : AI genererar utkast
    AI_förslag --> Under_bearbetning : Ändras av deltagare
    AI_förslag --> Workshopgranskad : Godkänns av workshop
    Under_bearbetning --> Workshopgranskad : Godkänns av workshop
    Workshopgranskad --> Bekräftad : Godkänns av PL
    Workshopgranskad --> Eskalerad : Målkonflikt/Styrgruppsfråga
    Bekräftad --> Eskalerad : Kräver högre beslut
    Eskalerad --> Fastställd : Beslut av styrgrupp
    Bekräftad --> Fastställd : Beslut av styrgrupp
    Fastställd --> Under_bearbetning : Begäran om ändring (CR)
```

---

## 2. Workshopssteg 0 till 10

Planeringsprocessen består av 11 steg (0–10). Nedan beskrivs syfte, deltagare, input, AI:s roll och förväntat resultat för varje steg.

### Steg 0: Projektdirektiv
* **Syfte:** Etablera projektets basförutsättningar och starta upp den digitala modellen.
* **Deltagare:** Projektägare, Projektledare (PL).
* **Input:** Formellt projektdirektiv (t.ex. PDF/Word från universitetsledningen, såsom förstudiedirektivet för *Nytt HR- och lönesystem*), budgetram, tidsram.
* **AI:s roll:**
  * Analysera och strukturera inskickade dokument.
  * Extrahera preliminära effektmål, projektmål, kända intressenter samt budget- och tidsramar.
  * Skapa projektets grundmodell (grafstruktur) med status *Identifierad* på alla extraherade noder.
* **Resultat:** En initial grundmodell för projektet med importerade ramar.

### Steg 1: Effektmålsworkshop
* **Syfte:** Förstå uppdraget på djupet, förtydliga effektmålen och säkerställa att de är SMARTA.
* **Deltagare:** Styrgruppsmedlemmar, Projektägare, Projektledare.
* **Input:** Grundmodellen från Steg 0 samt pågående diskussion under workshoppen.
* **AI:s roll:**
  * **Analysera mål:** Utvärdera om målen är specifika, mätbara, accepterade, realistiska och tidsatta (SMART).
  * **Identifiera oklarheter:** Varna om ett mål är för vagt (t.ex. "öka användarvänligheten" utan målnivå).
  * **Föreslå formuleringar:** Ta fram konkreta förslag i realtid (t.ex. *"Öka andelen användare som upplever systemet som lättanvänt till 80 %"* baserat på diskussioner).
  * **Ställa kontrollfrågor:** Skicka frågor till workshopledarens skärm (t.ex. *"Hur ska den tänkta kostnadsbesparingen på 50 % mätas, och vad är baslinjen?"*).
* **Resultat:** Effektmål med mognadsgrad *Workshopgranskad* eller *Eskalerad till styrgrupp* (om beslut krävs på plats).

### Steg 2: Projektmålsworkshop
* **Syfte:** Konkretisera vad projektet ska leverera för att uppnå effektmålen.
* **Deltagare:** Projektledare, Projektgrupp (delprojektledare, specialister).
* **Input:** Godkända effektmål (Steg 1).
* **AI:s roll:**
  * **Identifiera målkonflikter:** Varna om projektmål motverkar varandra (t.ex. snäv tidsram kontra omfattande anpassningar).
  * **Hitta luckor:** Identifiera effektmål som helt saknar matchande projektmål.
  * **Säkerställa spårbarhet:** Koppla varje projektmål till minst ett överliggande effektmål.
* **Resultat:** Projektmål kopplade till effektmål (mognadsgrad *Workshopgranskad*).

### Steg 3: Riskanalys
* **Syfte:** Identifiera, klassificera och ta fram åtgärdsplaner för projektets risker.
* **Deltagare:** Projektgrupp, eventuellt nyckelintressenter.
* **Input:** Projektmål (Steg 2), externa förutsättningar (t.ex. marknadsanalys från förstudie).
* **AI:s roll:**
  * **Upptäcka risker i dialogen:** Lyssna på diskussionen och flagga när deltagare uttrycker oro (t.ex. *"Vi kanske inte hinner testa..."* blir en identifierad risk: *"Tidsbrist för acceptanstester"*).
  * **Klassificera risker:** Föreslå sannolikhet och konsekvens (1-5) samt placering i riskmatrisen baserat på historisk data från liknande UU-projekt.
  * **Föreslå åtgärder:** Föreslå standardiserade begränsningsåtgärder (t.ex. *"Inför skuggdrift under 12 månader för att minska migreringsrisk"*).
* **Resultat:** Ett strukturerat riskregister med kopplade åtgärder (mognadsgrad *Workshopgranskad*).

### Steg 4: Intressentanalys
* **Syfte:** Identifiera alla berörda parter och kartlägga deras behov.
* **Deltagare:** Projektgrupp, representanter för målgrupper.
* **Input:** Projektdirektiv och riskregister.
* **AI:s roll:**
  * **Identifiera intressenter:** Föreslå dolda intressenter (t.ex. *"Juridiska avdelningen på grund av molntjänstfrågan"* eller *"Säkerhetsavdelningen"*).
  * **Gruppera målgrupper:** Kategorisera intressenter (t.ex. Medarbetare, Chefer, Handläggare/Lönespecialister) och tillskriva dem standardbehov (t.ex. tillgänglighet, mobilitet, BankID-oberoende).
  * **Behovsmodellering:** Länka samman behov med projektmål och risker.
* **Resultat:** Intressentkarta och behovsmodell (mognadsgrad *Workshopgranskad*).

### Steg 5: Kommunikationsplan
* **Syfte:** Definiera kommunikationsaktiviteter för att hantera intressenternas behov.
* **Deltagare:** Projektledare, Kommunikatör, Projektgrupp.
* **Input:** Intressentanalys och behovsmodell (Steg 4).
* **AI:s roll:**
  * **Föreslå budskap:** Skapa utkast till kärnbudskap anpassade för olika målgrupper (t.ens. *"Varför byter vi system? Förenklad administration i vardagen"*).
  * **Föreslå aktiviteter:** Föreslå kommunikationskanaler och frekvens (t.ex. månatliga nyhetsbrev på Medarbetarportalen, informationsmöten för prefekter).
  * **Länka till målgrupper:** Säkerställa att ingen identifierad målgrupp saknar planerade kommunikationsinsatser.
* **Resultat:** En komplett kommunikationsplan (mognadsgrad *Workshopgranskad*).

### Steg 6: Omfattning och leveranser (Scope)
* **Syfte:** Definiera projektets faktiska leveransomfång och bryta ner det i arbetspaket.
* **Deltagare:** Projektgrupp.
* **Input:** Projektmål (Steg 2), Behovsmodell (Steg 4).
* **AI:s roll:**
  * **Identifiera leveranser:** Strukturera leveranserna i en Work Breakdown Structure (WBS) baserat på diskussionen.
  * **Koppla aktiviteter:** Identifiera vilka aktiviteter som krävs för respektive leverans.
  * **Flagga avvikelser (Varningssystem):**
    * *Aktivitet saknar mål:* Flagga aktiviteter som inte stöder något projektmål (scope creep).
    * *Mål saknar leveranser:* Flagga mål som inte har några planerade leveranser (ofullständig plan).
    * *Utanför avgränsning:* Varna om diskussionen glider in på områden som enligt direktivet är exkluderade (t.ex. *"utbildningsinsatser"* om förstudien exkluderat detta).
* **Resultat:** Leveransstruktur, definierade arbetspaket och omfattningsbeskrivning (mognadsgrad *Workshopgranskad*).

### Steg 7: Use cases (Användningsfall)
* **Syfte:** Beskriva hur leveranserna (främst systemstöd/processer) ska användas i praktiken.
* **Deltagare:** Verksamhetsutvecklare, representanter för användarna (t.ex. chefer, lönespecialister).
* **Input:** Leveransstruktur och målgruppsbehov (Steg 6 & 4).
* **AI:s roll:**
  * **Identifiera aktörer:** Matcha diskuterade roller mot aktörsdefinitioner (t.ex. "SINK-anställd", "Prefekt", "Lönehandläggare").
  * **Formulera scenarier:** Skriva kompletta flödesbeskrivningar (huvudscenarier och alternativscenarier, t.ex. *"Rapportera sjukfrånvaro utan BankID"*).
* **Resultat:** Användningsfallsmodell (Use cases) kopplad till leveranser (mognadsgrad *Workshopgranskad*).

### Steg 8: Testfall
* **Syfte:** Definiera hur leveranserna ska verifieras innan godkännande.
* **Deltagare:** Testledare, Projektgrupp, Verksamhetsrepresentanter.
* **Input:** Use cases (Steg 7), Risker (Steg 3).
* **AI:s roll:**
  * **Härleda testfall:** Automatiskt föreslå acceptanskriterier och testfall utifrån use cases (t.ex. *"Verifiera att SINK-anställd kan logga in och se rätt skattesats"*).
  * **Koppla till risker:** Säkerställa att testfall finns för att verifiera åtgärder mot högriskområden (t.ex. *"Testa datamigration av historiska löneuppgifter"*).
* **Resultat:** En testfallsmodell med spårbarhet bakåt till krav och risker (mognadsgrad *Workshopgranskad*).

### Steg 9: Konsistenskontroll (Gap-analys)
* **Syfte:** Genomföra en komplett logisk kontroll av hela projektplaneringsmodellen.
* **Deltagare:** Projektledare, Kvalitetssäkrare.
* **Input:** Hela projektgrafen (nätverket av alla artefakter).
* **AI:s roll:**
  * Kör en omfattande logisk regelanalys över hela datamodellen.
  * **Kontrollera följande bryggor:**
    1. Har alla *Effektmål* minst ett kopplat *Projektmål*?
    2. Har alla *Projektmål* minst en *Leverans*?
    3. Har alla *Leveranser* tilldelade *Aktiviteter*?
    4. Finns det *Risker* med rött riskvärde (konsekvens × sannolikhet ≥ 12) som saknar *Åtgärder*?
    5. Finns det *Målgrupper* med identifierade behov som saknar *Kommunikationsaktiviteter*?
    6. Finns det *Use cases* som helt saknar tillhörande *Testfall*?
    7. Finns det *Aktiviteter* eller *Leveranser* som inte kan spåras bakåt till något mål eller behov?
* **Resultat:** En genererad Gap-analysrapport med konkreta förbättringsförslag för projektmodellen.

### Steg 10: Generera projektplan
* **Syfte:** Sammanställa den färdiga projektplanen till ett formellt dokument.
* **Deltagare:** Projektledare.
* **Input:** Hela den kvalitetssäkrade och bekräftade projektmodellen (Steg 9).
* **AI:s roll:**
  * Läsa in Uppsala universitets officiella mall för projektplaner.
  * Mappa informationen från datamodellen (mål, risker, omfattning, WBS etc.) till rätt avsnitt i mallen.
  * Generera en komplett, formaterad projektplan (PDF/Word) inklusive bilagor (t.ex. riskmatris och kommunikationsmatris).
  * Skapa en "Spårbarhetsbilaga" som visar den underliggande länken mellan alla ingående delar.
* **Resultat:** En komplett, genererad projektplan redo för formellt beslut av styrgruppen (mognadsgrad *Bekräftad* till *Fastställd*).

---

## 3. AI-interaktionsmodeller under workshops

Systemet interagerar med deltagarna via tre huvudsakliga samarbetsmönster i realtid:

### A. Lyssna och Strukturera (Passivt läge)
* **Hur det fungerar:** AI:n lyssnar på gruppens diskussion (via röst-till-text) under workshoppen. 
* **Funktion:** Den söker efter nyckelbegrepp (mål, risker, intressenter) och fyller automatiskt i förslag i det digitala gränssnittet. 
* **Effekt:** Deltagarna slipper agera sekreterare och kan fokusera på diskussionen. AI:ns tolkningar visas som "AI-förslag" (Mognadsgrad 3) som gruppen kan justera.

### B. Proaktiv Intervention (Aktivt läge)
* **Hur det fungerar:** När AI:n upptäcker logiska brister, otydligheter eller avvikelser i realtid, skickar den en notis eller lägger en fråga på workshopskärmen.
* **Funktion:** AI:n avbryter inte med röst, utan skjuter in textbaserade puffar till workshopledaren, t.ex:
  > **AI-Puff: Otydlig avgränsning**
  > *Deltagarna diskuterar nu integration med system X. Enligt Steg 0 ligger system X utanför projektets omfattning. Vill ni utöka omfattningen (kräver ändringshantering) eller avbryta diskussionen?*

### C. Konsolidering och Syntes (Efterbearbetningsläge)
* **Hur det fungerar:** Efter en diskussionsrunda sammanfattar AI:n diskussionen och genererar strukturerade dokumentutkast.
* **Funktion:** Den tar råa mötesanteckningar, rösttranskriptioner och post-it-anteckningar och formulerar om dem till formella beskrivningar (t.ex. att formulera om en riskdiskussion till en formell riskbeskrivning med konsekvens, sannolikhet och åtgärd).
