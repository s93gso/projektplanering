# Wireframes och Användargränssnitt

Detta dokument beskriver användargränssnittets designkoncept för det AI-stötta projektplaneringssystemet, med tillhörande trådskisser (wireframes). Gränssnittet är utformat med Uppsala universitets grafiska profil i åtanke (med UU-röd `#990000` som primär accentfärg).

---

## 1. Koncept 1: Projektöversikt och Dashboard

Projektöversikten ger projektledaren och styrgruppsmedlemmar en snabb bild av projektets mognad, pågående aktiviteter samt rekommenderade åtgärder från systemets AI.

![Projektöversikt](file:///c:/Users/gunso745/OneDrive%20-%20Uppsala%20universitet/projektplanering/docs/img/project_dashboard.png)

### Beskrivning av gränssnittet:
- **Timeline-meny (Vänster):** Visar processens steg (Steg 0 till 10). Varje steg har en statusindikator (grön bock för klart/fastställt, gul cirkel för pågående, grå cirkel för ej påbörjad).
- **Mognadsindex (Mitten):** En stor, cirkulär mätare som visar den samlade projektmognaden (t.ex. 62 %). Denna mätare är klickbar och leder till en detaljerad mognadsrapport.
- **AI-Kvalitetsnotiser (Höger):** Visar kritiska varningar från systemets konsistenskontroll (t.ex. *"Risken RSK-002 saknar åtgärd"*).
- **Projektdata (Botten):** Visar basdata extraherad från projektdirektivet, tidslinje och tilldelad budget.

---

## 2. Koncept 2: Arbetsyta för Artefakter (Exempel: Riskanalys)

Arbetsytan är en delad skärm (split-screen) utformad för att underlätta inmatning samtidigt som användaren får realtidsstöd från AI-motorn.

![Arbetsyta Riskanalys](file:///c:/Users/gunso745/OneDrive%20-%20Uppsala%20universitet/projektplanering/docs/img/artifact_workspace.png)

### Beskrivning av gränssnittet:
- **Inmatningsformulär (Vänster):** Tydliga formulärfält för den valda artefakten. För risker visas fält för orsak, konsekvens, sannolikhet, påverkan samt riskägare.
- **Interaktiv Riskmatris (Mitten):** En visuell 5x5-riskmatris. När användaren väljer värden för sannolikhet och påverkan markeras risken automatiskt i rätt färgfält i matrisen.
- **AI Co-pilot (Höger):** En panel som körs parallellt med inmatningen. Den ger förslag i realtid, t.ex:
  - *Formuleringsförbättringar* för att göra riskbeskrivningen mer konkret.
  - *Standardåtgärder* hämtade från liknande projekt.
  - *Kopplingsförslag* för att länka risken till projektmål.

---

## 3. Koncept 3: HTML-Preview och Gap-analys

Detta gränssnitt visar den slutgiltiga projektplanen renderad i tillgängligt HTML-format sida vid sida med systemets valideringsrapport.

![HTML-Preview och Validering](file:///c:/Users/gunso745/OneDrive%20-%20Uppsala%20universitet/projektplanering/docs/img/html_preview.png)

### Beskrivning av gränssnittet:
- **Dokumentförhandsgranskning (Vänster):** En interaktiv, fullt formaterad HTML-vy av den blivande projektplanen. Den följer Uppsala universitets officiella dokumentstruktur och uppfyller WCAG 2.2 AA (struktur med rätt rubrikhierarki, tillgängliga tabeller och kontraster).
- **Valideringspanel (Höger):** Visar delpoäng för de fyra deldimensionerna:
  - *Fyllnadsgrad (94 %)*
  - *Kvalitetsgrad (88 %)*
  - *Förankringsgrad (75 %)*
  - *Spårbarhetsgrad (82 %)*
- **Lås och fastställ (Botten):** Knappar för att spara eller formellt fastställa projektplanen (låsa motändringar).
