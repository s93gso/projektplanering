# Risker och Antaganden

Detta dokument beskriver de risker som är förknippade med införandet av det AI-stötta projektplaneringssystemet vid Uppsala universitet, samt de grundläggande antaganden som systemets design vilar på.

---

## 1. Riskanalys för systemets införande

Riskerna värderas på en skala 1–5 för Sannolikhet (S) och Konsekvens (K), där Riskvärde (RV) beräknas som `S * K` (1–25).

### ⚠️ R-1: Användarmotstånd mot den relationella modellen
- **Beskrivning:** Projektledare är vana vid att arbeta i linjära Word-dokument. Att tvingas tänka i noder och relationer kan upplevas som administrativt krångligt och tidskrävande.
- **Värdering:** Sannolikhet: 4, Konsekvens: 3 (RV: 12 - Hög)
- **Motåtgärd:**
  - Gränssnittet (formulären) skall dölja den bakomliggande grafkomplexiteten. Användaren fyller i enkla fält, och kopplingarna görs intuitivt.
  - Visa värdet direkt genom att automatiskt generera spårbarhetsrapporter och visa varningar som faktiskt hjälper projektledaren att upptäcka fel tidigt.

### ⚠️ R-2: AI-hallucinationer och felaktiga slutsatser vid extraktion
- **Beskrivning:** AI-motorn kan vid import av direktiv eller kvalitetsgranskning av effektmål hallucinera, feltolka text eller ge felaktiga kvalitetsomdömen.
- **Värdering:** Sannolikhet: 3, Konsekvens: 3 (RV: 9 - Medium)
- **Motåtgärd:**
  - Principen "Människor leder" tillämpas strikt. Inga AI-genererade texter eller relationer sparas som "sanna" utan att projektledaren aktivt godkänt dem.
  - AI-förslag skall ha en tydlig visuell märkning (t.ex. status *AI-förslag*) i gränssnittet tills de godkänts.

### ⚠️ R-3: Datasekretess och GDPR-överträdelser
- **Beskrivning:** Projektdirektiv och planer kan innehålla konfidentiell information eller personuppgifter (t.ex. namn på tilltänkta resurser) som skickas till externa LLM-tjänster som inte uppfyller UU:s säkerhetskrav.
- **Värdering:** Sannolikhet: 3, Konsekvens: 5 (RV: 15 - Hög)
- **Motåtgärd:**
  - Systemet skall specificeras att enbart integrera med GDPR-kompatibla LLM-instanser via Uppsala universitets egna säkra molnavtal (t.ex. Microsoft Azure OpenAI med sluten databehandling) eller lokalt hostade modeller.
  - Ingen data som skickas via systemets API:er får användas för modellträning av externa leverantörer.

### ⚠️ R-4: Otillräckligt deltagande i förankringsflödet
- **Beskrivning:** Styrgruppsmedlemmar och sakkunniga ignorerar notiser om att bekräfta eller fastställa artefakter, vilket leder till att projektplaneringen "fastnar" på låga mognadsgrader.
- **Värdering:** Sannolikhet: 4, Konsekvens: 4 (RV: 16 - Hög)
- **Motåtgärd:**
  - Gränssnittet för granskare skall vara extremt enkelt och mobilanpassat (t.ex. en-klicks-godkännande via en säker länk i ett e-postmeddelande, utan krav på att navigera i projektverktyget).
  - Möjlighet att delegera förankring eller registrera beslut manuellt vid fysiska möten skall finnas som reservrutin.

---

## 2. Kritiska antaganden (Assumptions)

Systemets framgång och tekniska genomförbarhet vilar på följande antaganden:

- **A-1 (Organisatoriska roller):** Vi antar att Uppsala universitet har väldefinierade roller i sin projektmodell (t.ex. Projektledare, Projektägare, Styrgrupp, Sakkunniga) som kan mappas till behörighetssystemet i verktyget.
- **A-2 (Teknisk infrastruktur för inloggning):** Vi antar att UU har en tillgänglig Single Sign-On-infrastruktur (SAML2/OIDC) som gör det möjligt att inte bara autentisera användare, utan även läsa in deras organisationskod och rollbeskrivningar.
- **A-3 (Metodstödskrav):** Vi antar att universitetets ledning och IT-styrning stödjer övergången till ett strukturerat planeringsverktyg och är villiga att göra det till en rekommenderad eller obligatorisk del av projektinitieringen.
- **A-4 (Kompatibilitet med UU:s mallar):** Vi antar att UU:s officiella projektplaneringsmallar kan representeras fullt ut med hjälp av de 16 specificerade artefakterna och deras relationer utan att information går förlorad.
