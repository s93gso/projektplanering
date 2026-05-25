# Design och Kravspecifikation: AI-stött system för projektplaner (Uppdaterad)

Denna plan beskriver hur vi kommer att utforma kravspecifikationen och systemdesignen för det AI-stötta planeringsverktyget i enlighet med de uppdaterade instruktionerna. 

Projektets fokus har skiftat från ett avancerat realtidsbaserat workshopverktyg till en **förankringsstyrd insamlingsprocess med HTML-output (MVP)**, som kombinerar strukturerad manuell inmatning, import av projektdirektiv, regelbaserad kvalitetsbedömning samt explicit spårbarhet mellan 16 centrala projektartefakter.

## User Review Required

> [!IMPORTANT]
> - **MVP-avgränsning:** Systemet ska specificeras som en webbapplikation med styrda frågor, formulär och AI-analys. Realtidsavlyssning av workshops och avancerad agentorkestrering skjuts till framtida vidareutveckling.
> - **Regelbaserad bedömningsmotor:** Bedömningen av artefaktmognad sker längs 5 dimensioner (fyllnadsgrad, kvalitet, förankring, spårbarhet, projektmognad) och baseras på explicita regler och poängsättning, snarare än enbart generella LLM-bedömningar.
> - **Relationell kärna:** Informationsmodellen ska behandla relationer mellan artefakter (t.ex. *Risk hotar Mål*, *Aktivitet producerar Leverans*) som centrala element, vilket gör att projektplanen kan genereras som en vy över denna modell.

## Proposed Changes

Vi kommer att leverera de 15 efterfrågade punkterna fördelade på 9 dokument under `/docs/`:

### 📄 Dokumentstruktur

#### [MODIFY] [01_vision_och_process.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/01_vision_och_process.md) (Tidigare `01_processbeskrivning.md`)
- **Leverabel 1 & 2:** Problemformulering, produktvision och den reviderade processbeskrivningen för MVP:n (från direktiv till HTML-mall).
- **Mognadsgrader:** Beskrivning av artefakternas livscykel och statusar (ej påbörjad till fastställd).

#### [NEW] [02_anvandare.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/02_anvandare.md)
- **Leverabel 3 & 4:** User personas (t.ex. Projektledare, Styrgruppsrepresentant, Sakkunnig) och deras User Journeys genom planeringsprocessen.

#### [NEW] [03_use_cases.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/03_use_cases.md)
- **Leverabel 5:** Systemets use cases (t.ex. Importera direktiv, Komplettera riskbeskrivning, Genomföra konsistenskontroll, Förankra effektmål).

#### [NEW] [04_datamodell.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/04_datamodell.md)
- **Leverabel 6, 7 & 8:** Domänmodell, informationsmodell och artefaktmodell för de 16 centrala artefakterna samt relationerna mellan dem.

#### [NEW] [05_bedomningsmodell.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/05_bedomningsmodell.md)
- **Leverabel 9:** Detaljerad specifikation av bedömningsmodellen för artefaktmognad, inklusive dimensioner, poängregler och gränsvärden.

#### [NEW] [06_skisser.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/06_skisser.md)
- **Leverabel 10:** Trådskisser (wireframes) för projektöversikt, processvy, arbetsytor (artefaktvy) och HTML-preview (genererade med `generate_image` med UU-röd `#990000` som accent).

#### [NEW] [07_kravspecifikation.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/07_kravspecifikation.md)
- **Leverabel 11 & 12:** Funktionella och icke-funktionella krav (särskilt tillgänglighetskrav enligt WCAG 2.2 AA, spårbarhet och säkerhet).

#### [NEW] [08_risker_och_antaganden.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/08_risker_och_antaganden.md)
- **Leverabel 13:** Riskanalys för systemets införande samt nödvändiga antaganden för projektets framgång.

#### [NEW] [09_mvp_och_framtid.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/09_mvp_och_framtid.md)
- **Leverabel 14 & 15:** Prioriterad MVP-avgränsning (in/out) samt förslag till framtida vidareutveckling (realtidslyssning, SharePoint-integration, etc.).

---

## Verification Plan

### Manuell verifiering
- Säkerställa att alla 15 leverabler från avsnitt 11 i instruktionerna är fullständigt dokumenterade.
- Kontrollera att den gamla realtidsavlyssningsprocessen har ersatts av den guidade insamlingsprocessen i processbeskrivningen.
- Verifiera att ingen kod eller teknikval (såsom val av specifik databas eller frontendramverk) har föreskrivits.
- Kontrollera att wireframes i `docs/06_skisser.md` är korrekt inbäddade.
