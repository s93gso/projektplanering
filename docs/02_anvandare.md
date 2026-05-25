# Användare: Personas och Användarresor

Detta dokument beskriver de tre centrala användarrollerna (personas) för det AI-stötta projektplaneringssystemet vid Uppsala universitet, samt deras respektive användarresor (User Journeys) genom planeringsprocessen.

---

## 1. Personas

### Persona 1: Projektledaren Karin
- **Namn:** Karin Lindgren (45 år)
- **Roll:** Senior projektledare vid IT-avdelningen på Uppsala universitet.
- **Bakgrund:** Har lett flera digitaliseringsprojekt inom högskolesektorn. Är certifierad inom projektstyrning (t.ex. PM3/PPS) men upplever att det administrativa arbetet med att skriva och uppdatera dokument tar för mycket tid från det faktiska ledarskapet.
- **Mål:**
  - Ta fram en högkvalitativ, realistisk och logiskt sammanhängande projektplan på kortare tid.
  - Säkerställa att alla viktiga intressenter och risker identifieras tidigt.
  - Få ett starkt och tydligt ägarskap från styrgruppen.
- **Utmaningar:**
  - Att hålla ordning på alla kopplingar mellan mål, risker, intressenter och aktiviteter när ändringar sker.
  - Att få styrgruppens medlemmar att faktiskt läsa och sätta sig in i projektplanen innan beslutsmöten.
  - Att hantera scope creep (att projektet sväller utan formella beslut).

### Persona 2: Styrgruppsrepresentanten Olof
- **Namn:** Olof Bergqvist (58 år)
- **Roll:** Avdelningschef och styrgruppsordförande för stora administrativa IT-projekt vid UU.
- **Bakgrund:** Har arbetat inom akademin och universitetsförvaltningen i 25 år. Sitter i flera styrgrupper parallellt med sitt ordinarie linjeansvar.
- **Mål:**
  - Säkerställa att universitetets investeringar ger avsedd nytta (effektmål).
  - Ha full koll på projektets övergripande status, risker och budgetföljsamhet.
  - Ta beslut baserade på välgrundade och kvalitetssäkrade underlag.
- **Utmaningar:**
  - Har mycket begränsat med tid och hinner sällan läsa 80-sidiga Word-dokument inför styrgruppsmöten.
  - Tycker att traditionella projektplaner ofta är för oprecisa gällande hur effektmålen faktiskt ska mätas och följas upp.

### Persona 3: Den sakkunniga medarbetaren Anna
- **Namn:** Anna Sjöberg (38 år)
- **Roll:** Lönespecialist på HR-avdelningen.
- **Bakgrund:** Expert på UU:s interna processer för lönehantering, särskilt gällande utländska gästforskare och SINK-skatt. Kommer att vara en viktig slutanvändare av det nya HR- och lönesystemet.
- **Mål:**
  - Säkerställa att det nya systemet stödjer verksamhetens faktiska vardagsbehov och undantagsfall.
  - Bidra med sin specialistkompetens utan att drunkna i projektadministration.
- **Utmaningar:**
  - Har ett tungt operativt linjearbete och begränsad tid att delta i projektmöten.
  - Upplever ofta att projektledare inte förstår de detaljerade regelverken och att hennes synpunkter "försvinner" i de slutliga projektdokumenten.

---

## 2. Användarresor (User Journeys)

### Användarresa 1: Karin initierar projektet och utför riskanalys
Karin har fått i uppdrag att planera projektet "Nytt HR- och lönesystem".

1. **Initiering (Steg 0):**
   - Karin loggar in i systemet och skapar ett nytt projekt.
   - Hon laddar upp universitetsledningens inskickade *Förstudiedirektiv* i PDF-format.
   - AI:n analyserar dokumentet och föreslår inom 30 sekunder projektets basdata: bakgrund, budgetram, tidsramar samt tre preliminära effektmål. Karin granskar och sparar dessa (status: *AI-förslag*).
2. **Kvalitetssäkring av effektmål (Steg 1):**
   - Karin öppnar arbetsytan för effektmål. AI:n flaggar för att ett av effektmålen ("Förenklad administration") inte är SMART eftersom det saknar målnivå och mätmetod.
   - AI:n föreslår: *"Minska handläggningstiden för nyanställningar med 25 % mätt via ärendehanteringssystemet"*. Karin godkänner förslaget och bjuder in styrgruppsordföranden Olof via systemet för att bekräfta det.
3. **Riskanalys (Steg 3):**
   - Under en planeringsworkshop med projektgruppen matar Karin löpande in identifierade risker i systemet.
   - För risken *"Bristande integration med UU:s identitetshantering"* föreslår AI:n automatiskt en riskvärdering (Sannolikhet: 3, Konsekvens: 4 = Risknivå 12) samt föreslår tre standardiserade UU-åtgärder.
   - Karin tilldelar risken till IT-arkitekten som riskägare och sparar åtgärden (status: *Granskad*).

### Användarresa 2: Olof granskar och förankrar effektmål
Olof sitter på tåget och får en notis i mobilen om att Karin har förberett effektmålen för granskning.

1. **Snabböversikt:**
   - Olof loggar in på surfplattan. Han möts av en ren dashboard som visar att projektet har ett mognadsindex på 62 %.
   - Han klickar sig in på *Effektmål* och ser de tre målen. Systemets bedömningsmotor visar att fyllnadsgraden är 100 % och kvalitetsgraden är 92 % (baserat på att de nu är mätbara och tidsatta).
2. **Beslut och förankring:**
   - Olof ser att Karin har lagt till en anteckning om att HR-direktören har konsulterats angående målet om minskad handläggningstid (status: *Förankrad* hos HR).
   - Olof klickar på *Fastställ* för effektmålen. De blir nu låsta i systemet och kan inte ändras utan en formell ändringsbegäran. Olof känner sig trygg eftersom han ser exakt vem som har varit involverad och att målen är mätbara.

### Användarresa 3: Anna bidrar med målgruppsbehov
Anna har bjudits in till en workshop för att kartlägga målgruppsbehov i projektet.

1. **Workshoppen (Steg 4):**
   - Karin delar systemets vy för *Målgruppsbehov* på storskärmen.
   - Anna förklarar: *"Vi måste kunna hantera utländska gästforskare utan svenskt personnummer direkt från dag ett, annars blir det kaos i utbetalningarna."*
   - Karin skriver in detta i fältet för målgruppen "Lönehandläggare".
2. **Koppling och AI-stöd:**
   - AI:n föreslår att koppla detta behov till projektmålet *"Säkerställa korrekt utbetalning"* samt flaggar för att behovet har koppling till en tidigare identifierad risk gällande personuppgiftslagstiftning för utländska medborgare.
   - AI:n skapar också ett utkast till ett use case: *"Registrera utländsk gästforskare"*.
3. **Verifiering i efterhand:**
   - Dagen efter får Anna en länk via e-post för att granska sin inmatade feedback.
   - Hon loggar in på sin dator och ser behoven och det föreslagna use caset presenterat på ett enkelt sätt.
   - Hon klickar på *Bekräfta som korrekt*. Hon upplever att hennes tid har respekterats och att hennes röst har blivit hörd och spårad på ett konkret sätt.
