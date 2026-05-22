# Design och Kravspecifikation: AI-stött system för projektplaner

Denna plan beskriver hur vi kommer att utforma kravspecifikationen och systemdesignen för det AI-stötta verktyget för framtagning av projektplaner vid Uppsala universitet. 

I enlighet med instruktionerna kommer **ingen implementation eller val av teknik/specifika ramverk** att utföras. Fokus ligger helt på analys, processbeskrivning, användarperspektiv, informationsmodellering och konceptuell systemdesign.

## User Review Required

> [!IMPORTANT]
> - **Grafmodell vs Dokument (Designbeslut):** I enlighet med princip 4 ("Spårbarhet") och designprincipen föreslår vi att systemets kärna ska baseras på en **grafbaserad kunskapsmodell** där mål, risker, intressenter etc. är noder, och projektplanen endast är en genererad vy (projektion) av denna graf. Vi kommer att analysera för- och nackdelar med denna hypotes i modellfilen.
> - **Språk:** Alla dokument och specifikationer kommer att skrivas på **svenska** i enlighet med användarens förfrågan.
> - **Wireframe-generation:** Vi kommer att använda `generate_image` för att skapa konceptuella skisser av gränssnittet (t.ex. workshop-dashboard och grafvy) och bädda in dessa i dokumentationen.

## Open Questions

> [!NOTE]
> - Finns det några specifika färger eller grafiska riktlinjer för Uppsala universitet (t.ex. UU-röd, UU-blå) som vi bör använda i wireframes/skisser? (Vi föreslår UU-röd `#990000` som primär accentfärg).
> - Vill du att vi använder Mermaid-diagram för domän- och processmodeller för att göra dem visuellt interaktiva i markdown-filerna?

## Proposed Changes

Vi kommer att skapa en serie strukturerade dokument under `/docs/` som täcker de 12 efterfrågade leverablerna:

### Dokumentation av krav och design

#### [NEW] [01_processbeskrivning.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/01_processbeskrivning.md)
Beskrivning av workshopsstegen (Steg 0 till 10), hur AI:n interagerar i realtid (lyssna, analysera, varna), samt hur artefakter växer fram successivt.

#### [NEW] [02_anvandare.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/02_anvandare.md)
Användarpersonas (t.ex. Projektledare, Workshopdeltagare/expert, Styrgruppsmedlem) samt deras User Journeys genom planeringsprocessen.

#### [NEW] [03_use_cases.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/03_use_cases.md)
Use cases för själva systemet (t.ex. "Skapa projektdirektiv", "Analysera effektmål under workshop", "Konsistensprövning av projektgraf").

#### [NEW] [04_datamodell.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/04_datamodell.md)
Domänmodell och Informationsmodell. Utvärdering av hypotesen om en grafbaserad kunskapsmodell (för- och nackdelar) samt entitetsdefinitioner (mål, risker, intressenter, testfall etc.) och deras relationer.

#### [NEW] [05_arkitektur.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/05_arkitektur.md)
Konceptuell systemarkitektur (dataskikt, analys/AI-skikt, integrationslager och presentationsskikt) utan att specificera konkreta teknologier.

#### [NEW] [06_skisser.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/06_skisser.md)
Wireframes och designkoncept. Kommer att innehålla inbäddade konceptbilder genererade med bildverktyg.

#### [NEW] [07_kravspecifikation.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/07_kravspecifikation.md)
Funktionella krav (strukturerade per process/modul) och icke-funktionella krav (t.ex. tillgänglighet enligt WCAG 2.2 AA, säkerhet, spårbarhet, integrationskrav).

#### [NEW] [08_risker_och_antaganden.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/08_risker_och_antaganden.md)
Riskanalys för systemets införande och antaganden för projektets framgång.

#### [NEW] [09_mvp.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/09_mvp.md)
Prioriterad MVP-avgränsning med fasindelning för utveckling.

---

## Verification Plan

### Manuell verifiering
- Säkerställa att alla 12 punkter från uppdraget är fullständigt adresserade i dokumenten.
- Verifiera att ingen kod eller teknikval (såsom val av databas, molnleverantör, eller ramverk) nämns som fastställda beslut i dokumenten.
- Kontrollera att alla genererade wireframes är inbäddade och synliga i [06_skisser.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/06_skisser.md).
- Verifiera att länkarna fungerar och att ändringarna har pushats till GitHub.
