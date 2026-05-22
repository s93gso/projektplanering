# CLAUDE.md — [Projektnamn]

> Läs hela denna fil innan du skriver kod.

---

## Projektidentitet

[Beskriv vad projektet är, vad det löser, och vad det INTE är.]

---

## Ovillkorliga regler

1. **Läs detta först** — Läs hela denna fil och relevanta specar i /specs/ innan du skriver kod.
2. **Fråga vid osäkerhet** — Bättre att fråga än att gissa.
3. **Testa alltid** — Ingen kod utan test. Ny kod utan test mergas inte.
4. **Minimal ändring** — En PR = ett problem. Ingen scope creep.
5. **Dokumentera beslut** — Arkitekturval motiveras skriftligt i /docs/decisions/ (ADR-format).
6. **API-kontrakt först** — Ingen implementation utan godkänd spec i /specs/.
7. **Peer review vid komplexa ändringar** — >3 filer eller auth/state/routing → plan → granskning → OK.
8. **Ingen fix-kaskad** — Fix skapar nytt fel → STOPP → grundorsak → plan → OK. Max 2 fixar i rad.
9. **Git-disciplin** — Se avsnittet nedan.
10. **Trovärdighet först** — Konflikt mellan "coolt" och "korrekt" → korrekt vinner. Alltid.

---

## Hårda tekniska invarianter

1. **Max 500 rader per fil** — källkod, test, dokument. Dela filen vid överskridning.
2. **Konfiguration i DB, inte i kod** — runtime-konfiguration lagras i databasen, inte i miljövariabler eller git.
3. **Ingen produktionskod utan test.**
4. **Validering vid systemgränser** — validera användarinput och externa API:er, inte intern kod.

---

## Substrat-först (före spec-skrivning)

Verifiera att det du bygger på faktiskt finns innan du skriver spec.

1. **Lista varje nytt kontrakt, API eller datakrav** specen kräver.
2. **Verifiera mot befintlig kod** med rad-exakta pekare.
3. **Markera status per krav:**
   - `exists` — substrat finns
   - `partial` — delar finns, gap dokumenterat
   - `missing` — inget substrat idag
4. **Tröskel:** fler än 2 `missing` eller 3 `partial` → skriv decomposition-plan först, inte full spec.

---

## Spec-granskning (obligatorisk)

Spara aldrig en spec utan att ha läst och kommenterat den kritiskt.

1. Läs hela specen.
2. Identifiera oklarheter, scope-risker, saknade kontrakt, konflikter med befintlig kod.
3. Presentera invändningar.
4. Spara/committa först efter att invändningarna hanterats.

---

## Git-disciplin

- **Branch** — Skapa från `main`: `<område>/<typ>/<beskrivning>`. Pusha aldrig direkt till `main`.
- **Commit** — `[Område] kort beskrivning`. Alla tester gröna innan commit.
- **PR** — PR är enda vägen in till `main`.
- **Merge** — Rebase merge till main.
- **Aldrig** force push, `--no-verify`, eller hoppa över hooks.

---

## Sessionsarbetsflöde

1. Branch från `main`
2. Implementera + tester
3. `pnpm typecheck && pnpm test` — grönt
4. Commit + push
5. PR mot `main`
6. CI grön
7. Merge

---

## Projektstruktur

```
/specs/          # API-kontrakt och feature-specar
/docs/decisions/ # ADR:er (arkitekturbeslut)
/docs/           # Övrig dokumentation
/src/            # Källkod
/test/           # Tester
```

---

## Kommandon

```bash
pnpm dev          # Starta server
pnpm test         # Kör tester
pnpm typecheck    # TypeScript-kontroll
```

---

## Produktionskvalitet

All kod ska tåla produktionstrafik från dag ett. "Det räcker för nu" är inte acceptabelt.

- **Ingen prototypkod i main.** Om det inte är produktionsredo, merga det inte.
- **Felhantering från dag 1.** Inte happy-path-only. Vad händer om databasen svarar långsamt? Om input saknar obligatoriska fält?
- **Skalbarhet från dag 1.** Queries som hämtar alla rader fungerar med 10 rader men kraschar med 100 000. Paginering och indexering hör till första implementationen.
- **Loggning och observerbarhet.** Strukturerad loggning (inte `console.log`). Audit trail. Hälsocheckar.

Tumregel: **Skulle du vara bekväm med att denna kod körs i produktion imorgon?**

---

## Kodregler

- **Pengar = `decimal.js`, alltid.** `number` förbjudet för monetära värden.
- **Auth på alla endpoints.** Zero Trust. Inga undantag, inte i dev, inte i test.
- **Varje mutation sparas.** Vem, vad, när, varför. `changedBy: 'api'` är förbjudet — alltid riktig användar-ID.
- **Inga hemligheter i koden.** `.env` + `.env.example` från dag 1.
- **Ingen direkt DB-access i controllers.** All persistens via ett dedikerat lager.

---

## Förbjudna genvägar

| Genväg | Rätt sätt |
|--------|-----------|
| Nyckel direkt i koden | `.env` + `.env.example` från dag 1 |
| Disable auth i dev | Auth aktiv i alla miljöer |
| `console.log` med känslig data | Strukturerad loggning, aldrig känslig data |
| `changedBy: 'api'` | Alltid riktig användar-ID |
| Query utan paginering | Paginering från start |
| Fire-and-forget persistering | Synkron persistering |
| "Fixar det sen" | Fixa nu eller dokumentera varför inte med tydlig plan |

---

## Definition of Done — per PR

### Funktionalitet
- [ ] Alla API-endpoints i specen implementerade
- [ ] Alla testkriterier passerar
- [ ] End-to-end: fungerar hela vägen från databas till UI

### Kvalitet
- [ ] Produktionsredo — klarar last, hanterar felfall, loggar tillräckligt
- [ ] Enhetstester skrivna och gröna
- [ ] Integrationstester vid API-anrop mellan komponenter
- [ ] Kodgranskning genomförd vid komplexa ändringar
- [ ] Inga kvarvarande TODO/FIXME utan kopplad issue

### Säkerhet
- [ ] Inga hemligheter i koden
- [ ] Alla nya endpoints kräver autentisering
- [ ] Audit-loggning på nya mutationer
- [ ] Tillgänglighet testad (se WCAG-avsnittet)

### Git
- [ ] Ren commit-historik, feature branch, PR

---

## Peer review — 6 destruktiva kriterier

1. **Flödestest** — Följ varje kodväg. Finns vägar som bryter?
2. **Antaganden** — Outtalade antaganden? Dokumenterade och verifierade?
3. **Edge cases** — Tomma listor, null, negativa, concurrent, timeout?
4. **Beroenden** — Externa beroenden nere/långsamma/ändras?
5. **Rollback** — Kan ändringen rullas tillbaka säkert?
6. **Grundorsak eller symptom** — Löser detta grundorsaken?

---

## WCAG 2.2 AA — Tillgänglighet

Tillgänglighet är en **kärnegenskap**, inte ett valfritt tillägg. Byggs in från start.

### Globala krav

Alla interaktiva komponenter ska stödja tangentbordsnavigering, skärmläsarkompatibilitet, synliga fokustillstånd, tillräcklig färgkontrast och minsta klickytestorlek. Förlita dig aldrig enbart på färg, hover eller musinteraktion.

### Tangentbord (WCAG 2.1.1)

| Tangent | Åtgärd |
|---------|--------|
| Tab / Shift+Tab | Flytta fokus framåt/bakåt |
| Enter / Space | Aktivera kontroll |
| Piltangenter | Navigera i listor och menyer |
| Escape | Stäng paneler eller dialoger |

### Fokussynlighet (WCAG 2.4.11)

```css
:focus-visible {
  outline: 2px solid var(--focus-color);
  outline-offset: 2px;
}
```

Ta **aldrig** bort fokuskonturer.

### Klickytestorlek (WCAG 2.5.8)

Minsta interaktiva yta: **24×24px**. Om visuella ikoner är mindre — utöka den klickbara ytan.

### Färgkontrast (WCAG 1.4.3)

| Typ | Minsta kontrast |
|-----|-----------------|
| Text < 18pt | 4.5:1 |
| Stor text ≥ 18pt | 3:1 |
| UI-komponenter (borders, ikoner) | 3:1 |

### Formulär (WCAG 3.3)

Varje input ska ha en label. Felmeddelanden ska vara textbaserade och programmatiskt kopplade till fältet:

```html
<label for="email">E-post</label>
<input id="email" aria-describedby="email-error" />
<div id="email-error" role="alert">Ogiltig e-postadress</div>
```

### Ikonknappar (WCAG 1.1.1)

```html
<button aria-label="Ta bort">
  <TrashIcon />
</button>
```

### Drag-and-drop

Tillhandahåll alltid tangentbordsalternativ (flytta upp/ned-knappar, kontextmeny). Drag-only är inte tillgängligt.

### Testning

- **axe-core** för komponenttester
- **Lighthouse accessibility audit** för helsidesanalys
- CI-kontroller för att förhindra regressioner

---

## ADR-mall

Skapa `/docs/decisions/NNN-titel.md` för varje arkitekturbeslut:

```markdown
# ADR NNN — Titel

## Status
Accepted

## Kontext
[Varför behövde vi fatta ett beslut?]

## Beslut
[Vad bestämde vi?]

## Konsekvenser
[Vad blir bättre? Vad blir svårare?]
```
