# Vision och Process: AI-stött system för projektplaner

Detta dokument beskriver problemformuleringen, produktvisionen, den guidade MVP-processen samt mognadsmodellen för det AI-stötta planeringssystemet vid Uppsala universitet.

---

## 1. Problemformulering och produktvision

### Problemformulering
Framtagning av projektplaner sker idag ofta genom att projektledare skriver linjära textdokument (t.ex. i Word) baserat på mallar. Denna metod lider av flera grundläggande brister:
- **Bristande spårbarhet:** Det är svårt att säkerställa att en aktivitet faktiskt bidrar till ett projektmål, att projektmålet stödjer ett effektmål, eller att en identifierad risk har en motåtgärd.
- **Skendokumentation:** Mallar fylls i för att "bli klara", snarare än att användas som ett verktyg för att tänka igenom projektets logik.
- **Dålig förankring:** Det är otydligt vem som har godkänt eller bidragit till specifika delar av planen (t.ex. om styrgruppen faktiskt har ägt effektmålen).
- **Svårbedömd kvalitet:** Det finns inga objektiva mätetal på hur "bra" eller komplett en projektplan är innan projektet startar.

### Produktvision
Visionen är att flytta fokus från att "skriva dokument" till att "planera strukturerat och spårbart". 

Systemet ska vara ett **metodstöd för en god planeringsprocess**. Genom en guidad, förankringsstyrd insamling bygger användarna en relationell modell (en graf) av projektet. AI används som en aktiv samtalspartner och kvalitetsgranskare som utmanar formuleringar, identifierar logiska luckor och bedömer mognad. Slutresultatet är inte bara en snyggt formaterad projektplan i HTML, utan ett projekt med avsevärt bättre förutsättningar att lyckas.

---

## 2. Processbeskrivning för MVP

MVP:n stödjer en guidad insamling i elva steg (Steg 0 till 10). Varje steg har en dedikerad arbetsyta i systemet och resulterar i att specifika artefakter skapas, kopplas samman och bedöms.

```
[Steg 0: Projektdirektiv] ─(Import/Extraktion)─> [Grunddata]
       │
[Steg 1: Effektmål] ──────(Förankras av Styrgrupp)
       │
[Steg 2: Projektmål] ─────(Kopplas till Effektmål)
       │
[Steg 3: Riskanalys] ──────(Risker, Riskägare & Åtgärder)
       │
[Steg 4: Intressenter] ────(Målgrupper & Behov)
       │
[Steg 5: Kommunikation] ──(Kanal, Ansvar, Budskap per målgrupp)
       │
[Steg 6: Omfattning] ─────(WBS: Leveranser & Aktiviteter)
       │
[Steg 7-8: Test/Use Case] ─(Valfritt: Scenarier & Verifiering)
       │
[Steg 9: Konsistens] ─────(Regelbaserad Gap-analys)
       │
[Steg 10: HTML-Preview] ──(Generering av färdig plan & bilagor)
```

### Steg 0: Projektdirektiv
- **Syfte:** Starta upp projektet utifrån befintliga ramar.
- **Input:** Ett uppladdat projektdirektiv (text eller PDF).
- **Process:** Användaren laddar upp dokumentet. AI:n extraherar och föreslår grunddata: bakgrund, syfte, preliminära mål, budget- och tidsramar.
- **Output:** Projektets basprofil med status *AI-förslag finns*.

### Steg 1: Effektmål
- **Syfte:** Fastställa projektets förväntade nytta. Effektmålen ägs av styrgruppen.
- **Process:** Systemet guidar användaren att formulera effektmål. AI:n analyserar målen mot SMART-kriterierna (specifika, mätbara, accepterade, realistiska, tidsatta) och föreslår förbättringar.
- **Förankring:** Kräver godkännande av rollen *Styrgrupp*.

### Steg 2: Projektmål
- **Syfte:** Definiera vad projektet ska leverera för att nå effektmålen.
- **Process:** Projektgruppen anger projektmål och måste explicit länka varje projektmål till minst ett effektmål. AI:n flaggar föräldralösa mål och föreslår kopplingar.

### Steg 3: Riskanalys
- **Syfte:** Identifiera och bemöta hot mot projektet.
- **Process:** Användaren anger risker med orsak, konsekvens, sannolikhet (1-5), påverkan (1-5) samt riskägare och konkreta åtgärder.
- **AI-stöd:** AI:n hjälper till att särskilja risker från faktiska problem eller antaganden, samt föreslår standardåtgärder.

### Steg 4: Intressent- och målgruppsanalys
- **Syfte:** Kartlägga vilka som påverkas och vad de behöver.
- **Process:** Identifiering av intressenter som grupperas i målgrupper. För varje målgrupp definieras specifika behov (t.ex. utbildning, systemstöd, anpassning).

### Steg 5: Kommunikationsplan
- **Syfte:** Planera hur information sprids baserat på behov.
- **Process:** Skapa kommunikationsaktiviteter innehållande målgrupp, kanal, budskap, tidpunkt, ansvarig och önskad effekt.
- **AI-stöd:** Flaggar automatiskt om en målgrupp saknar matchande kommunikationsaktivitet.

### Steg 6: Omfattning, leveranser och aktiviteter
- **Syfte:** Definiera vad projektet ska göra.
- **Process:** Bryta ner omfattningen i leveranser (WBS) och aktiviteter. Varje leverans kopplas till ett projektmål, och varje aktivitet till en leverans.
- **AI-stöd:** Flaggar för scope creep (aktivitet utan målkoppling) eller ofullständighet (mål utan leverans).

### Steg 7: Use Cases (Valfritt)
- **Syfte:** Beskriva systemscenarier för användarna.
- **Process:** Skapa use cases kopplade till aktörer, leveranser och krav.

### Steg 8: Testfall (Valfritt)
- **Syfte:** Säkerställa kvalitet och acceptans.
- **Process:** Skapa testfall kopplade till use cases eller riskåtgärder för att verifiera leveransens korrekthet.

### Steg 9: Konsistenskontroll (Gap-analys)
- **Syfte:** Utföra en komplett logisk kontroll av hela projektmodellen innan generering.
- **Process:** Systemets regelmotor kör en analys över alla relationer och identifierar logiska gap (se regeldetaljer i [docs/05_bedomningsmodell.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/05_bedomningsmodell.md)).

### Steg 10: HTML-Preview & Export
- **Syfte:** Presentera den färdiga planen.
- **Process:** Systemet läser in projektgrafen och renderar en ifylld HTML-mall av projektplanen och dess bilagor (riskregister, kommunikationsplan, leveransplan) för slutgiltig granskning och export.

---

## 3. Status och förankringsstyrning

Varje enskild artefakt (t.ex. ett specifikt effektmål eller en risk) har en egen status i systemet för att visualisera dess livscykel:

1. **Ej påbörjad:** Arbetsytan är tom för denna artefakt.
2. **Pågår:** Användaren har börjat mata in information manuellt.
3. **AI-förslag finns:** Systemet har genererat ett utkast (t.ex. vid import av direktivet eller efter omformulering) som väntar på användarredigering.
4. **Granskad:** Projektgruppen har granskat och justerat artefakten. Den uppfyller grundläggande kvalitetskrav.
5. **Förankrad:** Den roll som berörs av artefakten har bekräftat innehållet (t.ex. att en målgruppsrepresentant bekräftat sina behov).
6. **Fastställd:** Formellt beslutat av ansvarig instans (t.ex. styrgruppen fastställer effektmål och den slutgiltiga planen). När en artefakt är fastställd blir den låst för ändringar (kräver ändringshantering för att låsas upp).

### Ansvariga roller för förankring:
- **Effektmål & Projektplan:** Styrgrupp / Projektägare.
- **Projektmål, Risker & Leveranser:** Projektledare / Projektgrupp.
- **Målgruppsbehov:** Respektive målgruppsrepresentant eller linjechef.
- **Kommunikationsplan:** Projektets kommunikatör.
