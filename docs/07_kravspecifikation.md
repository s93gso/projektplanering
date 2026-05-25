# Kravspecifikation: AI-stött projektplaneringssystem

Detta dokument specificerar de funktionella och icke-funktionella kraven för systemets MVP-version. Varje krav är försett med en unik identifierare för spårbarhet.

---

## 1. Funktionella krav (Functional Requirements - FR)

### 1.1 Import och initiering (FR-IMP)
- **FR-IMP-01:** Systemet skall kunna ta emot textfiler, PDF-dokument och HTML-filer som representerar projektdirektiv via en uppladdningsfunktion.
- **FR-IMP-02:** AI-motorn skall automatiskt extrahera och skapa utkast till:
  - Projektets basdata (bakgrund, syfte, tidsram, budget).
  - Preliminära effektmål och projektmål.
  - Kända intressenter och risker.
- **FR-IMP-03:** Systemet skall spara alla extraherade förslag med status *AI-förslag finns* och tillåta att projektledaren redigerar, sparar eller förkastar dem.

### 1.2 Arbetsyta för artefakter och relationer (FR-ART)
- **FR-ART-01:** Systemet skall tillhandahålla CRUD-funktionalitet (skapa, läsa, uppdatera, ta bort) för de 16 centrala planeringsartefakterna som enskilda objekt.
- **FR-ART-02:** Systemet skall tillåta att användaren upprättar explicit spårbarhet genom att länka samman noder i projektgrafen (t.ex. koppla en *Aktivitet* som en riskåtgärd till en *Risk*).
- **FR-ART-03:** AI-motorn skall löpande föreslå relevanta relationer mellan noder baserat på semantisk textanalys (t.ex. föreslå koppling mellan ett projektmål och ett effektmål).

### 1.3 Regel- och bedömningsmotor (FR-VAL)
- **FR-VAL-01:** Systemet skall automatiskt beräkna och visualisera fyllnadsgrad, kvalitetsgrad, förankringsgrad och spårbarhetsgrad för varje enskilt objekt samt för projektet som helhet enligt bedömningsmodellen.
- **FR-VAL-02:** Systemet skall köra en konsistenskontroll över projektgrafen och sammanställa en Gap-analysrapport som visar kritiska brister (t.ex. röda risker utan åtgärdsaktivitet).
- **FR-VAL-03:** AI-motorn skall leverera konkreta, textbaserade åtgärdsförslag för varje identifierat gap eller kvalitetssvaghet.

### 1.4 Förankring och arbetsflöde (FR-FLW)
- **FR-FLW-01:** Systemet skall tillåta att projektledaren skickar en förankringsförfrågan via en unik länk till en specifik användare eller roll.
- **FR-FLW-02:** Systemet skall tillhandahålla en förenklad vy för granskare där de kan bekräfta (status *Förankrad*) eller lämna kommentarer och begära komplettering (status *Behöver kompletteras*).
- **FR-FLW-03:** Systemet skall kräva att effektmål fastställs av rollen *Styrgruppsrepresentant* innan projektplanen kan slutgenereras.

### 1.5 HTML-preview och export (FR-OUT)
- **FR-OUT-01:** Systemet skall kunna sammanställa data från projektgrafen och rendera en komplett förhandsgranskning av projektplanen och dess bilagor (riskregister, kommunikationsplan etc.) i HTML-format.
- **FR-OUT-02:** Systemet skall tillåta att en fastställd projektplan låses och exporteras som en statisk, tillgänglighetsanpassad HTML-fil.

---

## 2. Icke-funktionella krav (Non-Functional Requirements - NFR)

### 2.1 Tillgänglighet enligt WCAG 2.2 AA (NFR-ACC)
- **NFR-ACC-01:** Gränssnittet skall vara fullt tillgängligt och uppfylla samtliga krav för **WCAG 2.2 AA**.
- **NFR-ACC-02 (Tangentbordsnavigering):** All funktionalitet och navigering i systemet skall kunna utföras enbart med tangentbord (Tab/Shift+Tab för fokus, Enter/Space för aktivering, pilknappar i listor, Escape för att stänga dialoger).
- **NFR-ACC-03 (Fokussynlighet):** Fokuserade element skall ha en tydlig visuell ram med minst `outline: 2px solid var(--focus-color)` och en offset på 2px. Fokuskonturer får aldrig döljas.
- **NFR-ACC-04 (Klickyta):** Alla klickbara ytor och interaktiva UI-komponenter skall ha en minsta storlek på 24×24px (44×44px för pekskärmar).
- **NFR-ACC-05 (Färgkontrast):** Kontrastförhållandet skall vara:
    - Minst 4.5:1 för vanlig text (mindre än 18pt).
    - Minst 3:1 för stor text (18pt eller större) samt för grafiska komponenter och ramar som förmedlar status.
- **NFR-ACC-06 (Formulär):** Varje inmatningsfält skall ha en programmatiskt kopplad `<label>` via `for`/`id`. Felmeddelanden skall visas i text och kopplas via `aria-describedby` till fältet samt ha rollen `role="alert"`.
- **NFR-ACC-07 (Ikoner):** Ikonknappar skall ha en beskrivande text via `aria-label` (t.ex. `<button aria-label="Ta bort risk">`).

### 2.2 Säkerhet och behörighet (NFR-SEC)
- **NFR-SEC-01:** Autentisering av användare skall ske via Uppsala universitets centrala identitetshantering (t.ex. Shibboleth/ADFS via SAML2 eller OpenID Connect).
- **NFR-SEC-02 (Behörighetskontroll):** Systemet skall tillämpa rollbaserad behörighet (RBAC) med följande grundroller:
  - *Projektledare:* Full skrivbehörighet i sina tilldelade projekt, rätt att begära förankring.
  - *Styrgruppsmedlem:* Läsbehörighet, rätt att fastställa/låsa effektmål och den slutgiltiga projektplanen.
  - *Sakkunnig/Medarbetare:* Läs- och skrivbehörighet på specifika tilldelade arbetsytor (t.ex. målgruppsbehov), rätt att bekräfta sin egen input.
- **NFR-SEC-03 (Audit Trail):** Systemet skall logga alla ändringar av artefakter (vem som ändrade, vad som ändrades, när det skedde och förändringens status). Loggen skall vara skrivskyddad.

### 2.3 Spårbarhet, integrationsbarhet och prestanda (NFR-TRC)
- **NFR-TRC-01:** Systemet skall tillhandahålla versionshantering på projektnivå. När en projektplan fastställs skall en oföränderlig baslinje (snapshot) av hela projektgrafen sparas.
- **NFR-TRC-02 (Dataintegritet):** Det skall vara tekniskt omöjligt att radera en nod som har aktiva beroenden (relationer) till andra noder utan att användaren först bekräftar raderingen av relationerna.
- **NFR-TRC-03 (Svarstider):** Svarstiden för regelbaserade konsistenskontroller över projektgrafen skall vara under 1 sekund för projekt med upp till 1 000 noder.
