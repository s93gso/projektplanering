# AI-stött system för framtagning av projektplaner (Uppsala universitet)

Detta repository innehåller kravspecifikation, domänmodellering och konceptuell systemdesign för ett AI-stött verktyg för framtagning av projektplaner vid Uppsala universitet (UU).

Systemet ska fungera som ett interaktivt metodstöd under workshops och hjälpa projektledare, projektgrupper och sakkunniga att successivt skapa, strukturera, kvalitetssäkra och dokumentera projektets olika delar (mål, risker, intressenter, aktiviteter etc.).

---

## 📌 Huvudprinciper för systemet

1. **Människor leder:** Projektledare, workshopledare, projektgrupp och styrgrupp fattar alla beslut. AI:n fungerar som en aktiv lyssnare, analytiker, och kvalitetssäkrare.
2. **Iterativ framtagning (Mognadsgrader):** Projektets artefakter växer fram successivt i workshopssteg (steg 0–10) och mognar genom sju nivåer (från *1. Identifierad* till *7. Fastställd*).
3. **Grafbaserad informationsmodell:** Systemets kärna bygger på en graf av sammankopplade entiteter (mål, intressenter, behov, risker, leveranser). Projektplanen (Word/PDF) är endast en genererad vy (projektion) av denna underliggande graf.
4. **Fullständig spårbarhet (Traceability):** Det ska finnas en obruten kedja av spårbarhet mellan effektmål, projektmål, intressenter, behov, risker, aktiviteter, leverabler, use cases och testfall.

---

## 📂 Projektstruktur och status

Vi befinner oss just nu i **specifikations- och designfasen**. *Ingen implementation, kod eller val av specifika databaser/ramverk görs i detta skede.*

```
/docs/                      # Kravspecifikationer och designbeskrivningar
  ├── 01_processbeskrivning.md  # Detaljerad beskrivning av workshopssteg 0-10 och AI-roll
  ├── implementation_plan.md    # Plan för designleverabler
  ├── task.md                   # Aktiv uppgiftslista / backlogg
  └── walkthrough.md            # Historik över genomförda steg
/docs/decisions/            # Arkitekturbeslut (ADR - Architecture Decision Records)
/specs/                     # API-kontrakt och funktionsspecar
/src/                       # Källkod (tom i denna fas)
/test/                      # Tester (tom i denna fas)
```

---

## 🤝 Samarbete och Bidra

Eftersom detta repository är publikt och vi samarbetar med mänskliga kollegor, följer vi strikt arbetsflödet som definieras i [CLAUDE.md](CLAUDE.md).

### Så bidrar du:
1. **Läs reglerna:** Bekanta dig med riktlinjerna och invarianterna i [CLAUDE.md](CLAUDE.md).
2. **Skapa en branch:** Utgå från `main` och namnge branchen enligt: `<område>/<typ>/<beskrivning>` (t.ex. `docs/feat/add-readme`).
3. **Skriv tydliga commits:** Använd formatet `[Område] kort beskrivning` (t.ex. `[Docs] Lägg till README för publikt repo`).
4. **Skapa en Pull Request:** Öppna en PR på GitHub och be en kollega eller AI-agenten granska ändringarna innan de mergas till `main`.
5. **Ingen kod i spec-fasen:** Se till att dokumentationen fokuserar på konceptuell design och krav, utan att låsa oss till specifika bibliotek eller databasteknologier.
