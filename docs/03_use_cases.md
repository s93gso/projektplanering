# Use Cases för Systemet

Detta dokument beskriver systemets centrala användningsfall (Use Cases) för det AI-stötta projektplaneringssystemet (MVP).

---

## UC-1: Importera och extrahera projektdirektiv
- **Huvudaktör:** Projektledare (Karin)
- **Beskrivning:** Systemet importerar ett ostrukturerat projektdirektiv, analyserar innehållet och skapar en initial projektstruktur.
- **Förutsättningar:** Projektledaren har skapat ett nytt tomt projekt i systemet.
- **Huvudflöde:**
  1. Projektledaren laddar upp ett projektdirektiv (i PDF-, HTML- eller textformat).
  2. Systemet läser in dokumentet och skickar textinnehållet till AI-motorn.
  3. AI-motorn analyserar texten och extraherar:
     - Basdata (projektnamn, bakgrund, syfte, tidsram, budgetram, organisation).
     - Preliminära effektmål och projektmål.
     - Kända intressenter och risker.
  4. Systemet skapar instanser för varje extraherad artefakt i datamodellen med status *AI-förslag finns*.
  5. Projektledaren får en visuell rapport över vad som har extraherats och kan godkänna, ta bort eller redigera förslagen.
- **Resultat:** En grundläggande projektmodell är etablerad och redo för bearbetning.

---

## UC-2: Skapa, redigera och koppla samman artefakter
- **Huvudaktör:** Projektledare (Karin) / Projektgruppsmedlem
- **Beskrivning:** Användaren matar manuellt in, redigerar eller kompletterar artefakter och definierar relationerna mellan dem.
- **Förutsättningar:** Projektmodellen är initierad.
- **Huvudflöde:**
  1. Användaren väljer en specifik arbetsyta (t.ex. *Riskanalys* eller *Målstruktur*).
  2. Användaren väljer att skapa en ny artefakt (t.ex. en ny risk) eller redigera en befintlig.
  3. Användaren fyller i nödvändiga fält (t.ex. riskbeskrivning, sannolikhet, konsekvens).
  4. Användaren upprättar explicit spårbarhet genom att koppla samman artefakten med andra (t.ex. länkar en riskåtgärd till en specifik *Aktivitet* och kopplar själva risken till ett *Projektmål*).
  5. AI-motorn föreslår relevanta kopplingar baserat på semantisk likhet i beskrivningarna (t.ex. *"Det verkar som att denna aktivitet bidrar till projektmål X, vill du länka dem?"*).
  6. Användaren sparar artefakten. Status sätts till *Granskad*.
- **Resultat:** Den relationella projektgrafen uppdateras med nya eller modifierade noder och relationer.

---

## UC-3: Förankra planeringsartefakt
- **Huvudaktör:** Projektledare (Karin)
- **Stödjande aktörer:** Styrgruppsrepresentant (Olof) / Målgruppsrepresentant (Anna)
- **Beskrivning:** En formell begäran om bekräftelse eller beslut skickas till en specifik roll för att säkerställa att planen är förankrad i verkligheten.
- **Förutsättningar:** Artefakten som ska förankras har status *Granskad*.
- **Huvudflöde:**
  1. Projektledaren klickar på "Begär förankring" för en eller flera artefakter (t.ex. en lista över målgruppsbehov).
  2. Systemet identifierar vilken roll som är ansvarig för förankringen (t.ex. lönespecialisten Anna för målgruppen lönehandläggares behov).
  3. Systemet skickar en notis med en direktlänk till den ansvarige granskaren.
  4. Granskaren loggar in och ser en förenklad vy av de berörda artefakterna och deras kopplingar.
  5. Granskaren kan antingen:
     - Klicka på *Bekräfta* (status ändras till *Förankrad*).
     - Skriva en kommentar och klicka på *Begär ändring* (status ändras till *Behöver kompletteras*).
  6. Projektledaren aviseras om beslutet.
- **Resultat:** Artefaktens förankringsstatus uppdateras i projektgrafen.

---

## UC-4: Genomföra konsistenskontroll och gap-analys
- **Huvudaktör:** Projektledare (Karin)
- **Beskrivning:** Systemets regelmotor utför en logisk kontroll av relationerna i projektgrafen för att identifiera brister i spårbarhet och logik.
- **Förutsättningar:** Flera steg i planeringsprocessen har genomförts.
- **Huvudflöde:**
  1. Projektledaren väljer att köra konsistenskontrollen (sker även automatiskt inför generering av projektplanen).
  2. Systemets regelmotor scannar hela projektgrafen mot definierade konsistensregler (t.ex. *Risker utan åtgärd*, *Effektmål utan projektmål*).
  3. Systemet sammanställer en lista över "Gap" och "Varningar".
  4. För varje identifierat gap ger AI-motorn ett förslag på hur det kan lösas (t.ex. föreslår en riskåtgärd baserat på riskbeskrivningen).
  5. Projektledaren kan klicka direkt på ett gap för att öppna den berörda arbetsytan och åtgärda bristen.
- **Resultat:** Systemet presenterar en Gap-analysrapport och spårbarhetsgraden uppdateras.

---

## UC-5: Förhandsgranska och generera HTML-projektmallar
- **Huvudaktör:** Projektledare (Karin)
- **Beskrivning:** Systemet kompilerar informationen från den relationella datamodellen till färdiga, ifyllda dokumentmallar i tillgängligt HTML-format.
- **Förutsättningar:** Projektets mognad är tillräckligt hög (inget kritiskt gap är oåtgärdat).
- **Huvudflöde:**
  1. Projektledaren väljer att förhandsgranska projektplanen.
  2. Systemet hämtar all strukturerad information från datamodellen (bakgrund, mål, risker, kommunikationsplan, WBS etc.).
  3. Systemet mappar informationen till Uppsala universitets officiella HTML-dokumentmallar.
  4. Projektledaren ser en interaktiv förhandsgranskning (HTML-preview) som är tillgänglighetsanpassad enligt WCAG 2.2 AA.
  5. Projektledaren kan klicka på specifika avsnitt i preview-läget för att hoppa direkt till motsvarande inmatningsformulär om ändringar behövs.
  6. Användaren väljer "Lås och Generera" (kräver att Olof har fastställt effektmål och plan).
- **Resultat:** En officiell, tidsstämplad version av projektplanen och dess bilagor genereras i HTML-format för publicering eller export.
