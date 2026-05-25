# Bedömningsmodell för Artefaktmognad

Detta dokument beskriver den bedömningsmotor som används för att mäta mognad, kvalitet och spårbarhet för projektets olika delar. Motorn bygger på en kombination av explicita, regelbaserade kontroller och AI-assisterade kvalitativa bedömningar.

---

## 1. De 5 bedömningsdimensionerna

Mognad mäts på en skala från 0 % till 100 % inom fem separata dimensioner.

```
       ┌─────────────────────────────────────────────────────────┐
       │             PROJEKTMOGNAD (Samlat index)               │
       └────────────────────────────┬────────────────────────────┘
                                    │
         ┌───────────────┬──────────┴────┬───────────────┐
         ▼               ▼               ▼               ▼
   Fyllnadsgrad    Kvalitetsgrad   Förankringsgrad Spårbarhetsgrad
    (Regelbaserad)   (AI-stödd)     (Statusbaserad)  (Grafanalys)
```

### 1.1 Fyllnadsgrad (Completeness)
Mäter huruvida alla nödvändiga fält och uppgifter är ifyllda för respektive objekttyp. Denna dimension är helt **regelbaserad**.

- **Regel:** Varje objekttyp har en lista över obligatoriska fält med tillhörande viktning.
- *Formel:* `Fyllnadsgrad = Summa(Ifyllda obligatoriska fälts vikt) / Summa(Alla obligatoriska fälts vikt)`

### 1.2 Kvalitetsgrad (Quality)
Bedömer om innehållet är begripligt, tillräckligt konkret, relevant och välformulerat. Denna dimension är **AI-stödd**.

- **Regel:** AI-motorn granskar fälten mot fastställda riktlinjer (t.ex. SMART-kriterier) och returnerar poäng samt rekommendationer.
- *Formel:* `Kvalitetsgrad = Genomsnitt av AI-bedömda kvalitetskriterier (0-100 %)`

### 1.3 Förankringsgrad (Anchoring)
Säkerställer att rätt roller och intressenter har varit involverade och bekräftat informationen.

- **Regel:** Varje objekttyp har en definierad ägare/granskare.
- *Formel:*
  - Ej bekräftad av någon: `0 %`
  - Utkast sparat av projektledare: `20 %`
  - Granskad och bekräftad av projektgruppen: `50 %`
  - Formellt bekräftad/signerad av primär intressent/ägarroll: `100 %`

### 1.4 Spårbarhetsgrad (Traceability)
Analyserar projektgrafens relationer för att upptäcka logiska luckor. Denna dimension är helt **regelbaserad via grafkontroll**.

- **Regel:** Kontrollerar existensen av giltiga inkommande och utgående relationer.
- *Formel:* `Antal uppfyllda spårbarhetsregler / Totalt antal tillämpliga spårbarhetsregler`

### 1.5 Samlad Projektmognad (Project Maturity Index)
Ett samlat index för hela projektet, beräknat som ett viktat genomsnitt av samtliga ingående objekts dimensioner.

- *Formel:* `Projektmognad = (Fyllnadsgrad * 0.25) + (Kvalitetsgrad * 0.25) + (Förankringsgrad * 0.25) + (Spårbarhetsgrad * 0.25)`

---

## 2. Detaljerade regler per central artefakt

Här följer specifika regler för de viktigaste artefakterna i MVP:n.

### 2.1 Effektmål (`EFM`)

- **Fyllnadsgrad (Obligatoriska fält):**
  - `beskrivning` (Vikt: 40 %)
  - `matmetod` (Vikt: 20 %)
  - `baslinje` (Vikt: 20 %)
  - `malvarde` (Vikt: 20 %)
- **Kvalitetsgrad (AI-regler):**
  - Uppfyller målet SMART-kriterierna? AI:n kontrollerar:
    1. *Specifikt:* Är målet tydligt avgränsat? (20 %)
    2. *Mätbart:* Finns en tydlig mätmetod? (20 %)
    3. *Accepterat:* Har en rimlig baslinje satts? (20 %)
    4. *Realistiskt:* Är målvärdet rimligt i förhållande till tidsram? (20 %)
    5. *Tidsatt:* Finns ett uppföljningsdatum? (20 %)
- **Förankringsgrad:**
  - Status *Bekräftad* av Projektledare: 40 %
  - Status *Fastställd* av Styrgruppsrepresentant (`Olof`): 100 %
- **Spårbarhetsgrad (Grafkontroll):**
  - Regeln *EFM-1:* Måste ha minst en inkommande relation från ett `Projektmål` (`PRM-X --bidrar_till--> EFM-Y`). (100 % eller 0 %)

### 2.2 Riskanalys (`RSK`)

- **Fyllnadsgrad (Obligatoriska fält):**
  - `orsak` och `konsekvens` (Vikt: 40 %)
  - `sannolikhet` (1-5) och `konsekvens_grad` (1-5) (Vikt: 30 %)
  - `riskagare` (Vikt: 30 %)
- **Kvalitetsgrad (AI-regler):**
  - Är orsak och konsekvens tydligt separerade? (Om orsak = konsekvens flaggas det av AI). (50 %)
  - Är riskbeskrivningen konkret och unik för detta projekt? (50 %)
- **Förankringsgrad:**
  - Status *Bekräftad* av Projektledare: 50 %
  - Bekräftad/Godkänd av angiven *Riskägare* i systemet: 100 %
- **Spårbarhetsgrad (Grafkontroll):**
  - Regeln *RSK-1:* Om `riskvarde >= 12` (Röd risk) MÅSTE det finnas en inkommande relation från en `Aktivitet` med rollen riskåtgärd (`AKT-X --hanterar--> RSK-Y`). (100 % eller 0 %)

### 2.3 Kommunikationsplan (`KOM`)

- **Fyllnadsgrad (Obligatoriska fält):**
  - `kanal` (Vikt: 20 %)
  - `budskap` (Vikt: 30 %)
  - `tidpunkt` (Vikt: 25 %)
  - `ansvarig` (Vikt: 25 %)
- **Kvalitetsgrad (AI-regler):**
  - Är budskapet anpassat efter målgruppen och kanalen? (100 % AI-skattning).
- **Förankringsgrad:**
  - Bekräftad av projektets utpekade *Kommunikatör*: 100 %
- **Spårbarhetsgrad (Grafkontroll):**
  - Regeln *KOM-1:* Måste ha en utgående relation till en `Målgrupp` (`KOM-X --riktas_till--> MLG-Y`). (50 %)
  - Regeln *KOM-2:* Måste ha en utgående relation till ett `Behov` (`KOM-X --bemoter--> BEH-Y`). (50 %)

---

## 3. Konsistenskontroll och kritiska Gap (Regelmotor)

Innan systemet tillåter att en officiell projektplan i HTML genereras görs en komplett Gap-analys. Följande **kritiska gap** ger 0 % i spårbarhetsgrad för de berörda noderna och blockerar formell fastställan av projektplanen:

1. **Öppna frågor:** Om det finns en `OppenFraga` med status *Ej stängd* som blockerar en annan nod.
2. **Föräldralösa projektmål:** Projektmål som saknar koppling till ett effektmål.
3. **Ofullständiga leveranser:** Leveranser som inte har några kopplade aktiviteter.
4. **Oåtgärdade röda risker:** Risk med riskvärde ≥ 12 som saknar en kopplad åtgärdsaktivitet.
5. **Kommunicerade spök-målgrupper:** Målgrupp som har identifierade behov men saknar kommunikationsaktiviteter.

### Exempel på Gap-rapport i systemet:
> ⚠️ **Kritiskt Gap identifierat (Spårbarhet):**
> Risken `RSK-002: Systemfel vid migrering` har ett beräknat riskvärde på 16 (Sannolikhet: 4, Konsekvens: 4). Risken saknar en kopplad riskåtgärd.
> * **AI-Förslag:** Skapa en ny aktivitet `Skuggsystem i 3 månader` och koppla som åtgärd för `RSK-002`.
