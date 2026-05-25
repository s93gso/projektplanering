# Domän- och Informationsmodell

Detta dokument beskriver systemets logiska datastruktur. Den bygger på en **relationell artefaktmodell** (en projektgraf) där projektplanen ses som en vy över ett nätverk av 16 centrala entiteter.

---

## 1. Analys: Dokumentbaserad vs. Relationell (Graf) modell

Innan vi definierar informationsmodellen har vi utvärderat två arkitektoniska tillvägagångssätt för hur projektinformationen lagras och hanteras.

| Aspekt | Dokumentbaserad modell (Traditionell) | Relationell/Grafbaserad modell (Systemets val) |
| :--- | :--- | :--- |
| **Datastruktur** | Ett enda linjärt textdokument (t.ex. en lång HTML-text eller Word-fil). | Ett nätverk av distinkta noder (mål, risker, etc.) sammankopplade med namngivna relationer. |
| **Spårbarhet** | Implicit och svag. Det krävs manuell läsning för att se om en aktivitet hänger ihop med ett mål. | Explicit och maskinläsbar. Systemet kan programmatiskt följa länkarna mellan alla delar. |
| **Kvalitetssäkring** | Svår. AI:n måste läsa stora textmassor och gissa relationer för att hitta gap. | Enkel och exakt. Systemet kör regelbaserade frågor (t.ex. "Sök noder av typ *Risk* som saknar utgående länk till *Åtgärd*"). |
| **Förankring** | Grovkornig. Hela dokumentet godkänns på en gång av styrgruppen. | Finkornig. Enskilda effektmål kan fastställas av styrgruppen, medan enskilda målgruppsbehov bekräftas av sakkunniga. |
| **Vy-generering** | Låst. Dokumentet är vad det är. | Flexibel. Samma datamodell kan projiceras som en projektplan, ett riskregister eller en kommunikationsplan. |
| **Nackdelar** | Leder ofta till inkonsistens, dolda risker och scope creep. | Högre initial komplexitet i databasdesign och gränssnitt för att hantera kopplingarna. |

**Slutsats:** För att uppnå de absolut nödvändiga kraven på *spårbarhet* och *kvalitetssäkring* specificeras systemet med en relationell kärna.

---

## 2. Domänmodell (Mermaid)

Nedan visas hur de 16 centrala planeringsartefakterna är kopplade till varandra i systemets domänmodell.

```mermaid
classDiagram
    direction TD
    class Projektdirektiv {
        +ID id
        +String bakgrund
        +String syfte
    }
    class Effektmal {
        +ID id
        +String beskrivning
        +String matmetod
    }
    class Projektmal {
        +ID id
        +String beskrivning
        +String prioritet
    }
    class Risk {
        +ID id
        +String orsak
        +String konsekvens
        +Int sannolikhet
        +Int konsekvens_grad
    }
    class Intressent {
        +ID id
        +String namn
        +String roll
    }
    class Malgrupp {
        +ID id
        +String namn
    }
    class Behov {
        +ID id
        +String beskrivning
    }
    class Kommunikationsaktivitet {
        +ID id
        +String budskap
        +String kanal
        +String tidpunkt
    }
    class Leverans {
        +ID id
        +String namn
        +String typ
    }
    class Aktivitet {
        +ID id
        +String namn
        +Date start
        +Date slut
    }
    class Arbetspaket {
        +ID id
        +String namn
    }
    class UseCase {
        +ID id
        +String flode
    }
    class Testfall {
        +ID id
        +String teststeg
        +String forvantat_resultat
    }
    class Beslut {
        +ID id
        +String motivering
    }
    class Antagande {
        +ID id
        +String beskrivning
    }
    class OppenFraga {
        +ID id
        +String beskrivning
    }

    Projektdirektiv --> Effektmal : extraherar
    Projektmal --> Effektmal : bidrar till
    Leverans --> Projektmal : uppfyller
    Aktivitet --> Leverans : producerar
    Aktivitet --> Arbetspaket : ingar i
    Risk --> Projektmal : hotar
    Risk --> Leverans : hotar
    Aktivitet --> Risk : hanterar (Atgard)
    Intressent --> Malgrupp : kategoriseras som
    Malgrupp --> Behov : har
    Kommunikationsaktivitet --> Malgrupp : riktas till
    Kommunikationsaktivitet --> Behov : bemoter
    UseCase --> Leverans : beskriver
    UseCase --> Malgrupp : har aktorer
    Testfall --> UseCase : verifierar
    Testfall --> Risk : verifierar atgard
    Beslut --> classDiagram : påverkar noder
    Antagande --> classDiagram : stödjer noder
    OppenFraga --> classDiagram : blockerar noder
```

---

## 3. Informationsmodell (Detaljerade entiteter)

Varje nod i projektgrafen delar en gemensam uppsättning **metadatafält**:
- `id` (Sträng, t.ex. `RSK-004`): Unik identifierare med typ-prefix.
- `titel` (Sträng): Kort sammanfattning av objektet.
- `status` (Enum): `ej_paborjad`, `pa_gar`, `ai_forslag`, `granskad`, `forankrad`, `faststalld`.
- `skapad_av` (Sträng / Referens): Användar-ID eller "AI-System".
- `skapad_datum` (Tidsstämpel).
- `forankrad_av` (Referens till Användarroll): Vem eller vilka som signerat/bekräftat.

Utöver metadata har respektive entitet följande specifika fält:

### 3.1 Projektdirektiv (`PRD`)
- `bakgrund` (Text): Projektets bakgrund.
- `syfte` (Text): Varför projektet genomförs.
- `budgetram` (Decimal): Maximal budget.
- `tidsram_slut` (Datum): Projektets tänkta slutdatum.
- `omfattning_inkluderat` (Text): Vad projektet ska göra.
- `omfattning_exkluderat` (Text): Vad projektet uttryckligen inte ska göra.

### 3.2 Effektmål (`EFM`)
- `beskrivning` (Text): Den förväntade effekten / nyttan.
- `matmetod` (Text): Hur effekten ska mätas (t.ex. enkät, loggdata).
- `baslinje` (Text / Tal): Nuvarande värde före projektstart.
- `malvarde` (Text / Tal): Önskat värde efter projektet.
- `uppfoljningsdatum` (Datum): När effekten ska mätas.

### 3.3 Projektmål (`PRM`)
- `beskrivning` (Text): Vad projektet ska uppnå under sin livstid.
- `prioritet` (Enum): `Hög`, `Medium`, `Låg`.

### 3.4 Risk (`RSK`)
- `orsak` (Text): Vad som kan utlösa risken.
- `konsekvens` (Text): Vad som händer om risken inträffar.
- `sannolikhet` (Int, 1-5): Bedömd risk (1=Mycket låg, 5=Mycket hög).
- `konsekvens_grad` (Int, 1-5): Bedömd effekt (1=Mindre, 5=Katastrofal).
- `riskvarde` (Int): Automatiskt beräknat fält (`sannolikhet * konsekvens_grad`, 1-25).
- `riskagare` (Referens till Användarroll).

### 3.5 Intressent (`INT`) och Målgrupp (`MLG`)
- `Intressent.roll_organisation` (Sträng): Titel och hemvist.
- `Intressent.paverkansgrad` (Int, 1-5): Hur mycket intressenten påverkar projektet.
- `Intressent.intressegrad` (Int, 1-5): Hur intresserad intressenten är av projektet.
- `Malgrupp.namn` (Sträng): Namn på gruppen (t.ex. "Prefekter", "Gästforskare").

### 3.6 Målgruppsbehov (`BEH`)
- `beskrivning` (Text): Behovet som måste tillfredsställas.
- `prioritet` (Enum): `Skall`, `Bör`, `Kan`.

### 3.7 Kommunikationsaktivitet (`KOM`)
- `kanal` (Sträng, t.ex. "Nyhetsbrev", "Informationsmöte").
- `budskap` (Text): Det huvudsakliga budskapet.
- `tidpunkt` (Sträng / Datum): När aktiviteten genomförs.
- `ansvarig` (Referens till Användarroll).
- `onskad_effekt` (Text): Vad vi vill uppnå med kommunikationen.

### 3.8 Leverans (`LEV`) och Aktivitet (`AKT`)
- `Leverans.typ` (Enum): `System`, `Process`, `Organisation`, `Utbildning`, `Annat`.
- `Leverans.mottagare` (Referens till Målgrupp).
- `Aktivitet.start` (Datum) och `Aktivitet.slut` (Datum).
- `Aktivitet.resurs` (Referens till Roll/Namn).

### 3.9 Arbetspaket (`APB`)
- `paketansvarig` (Referens till Roll).
- `beskrivning` (Text): Sammanfattning av ingående arbete.

### 3.10 Use Case (`UC`) och Testfall (`TST`)
- `UseCase.aktorer` (Lista med referenser till Målgrupper/Roller).
- `UseCase.preconditions` (Text).
- `UseCase.huvudflode` (Text, strukturerade steg).
- `UseCase.alternativflode` (Text).
- `Testfall.beskrivning` (Text): Vad som testas.
- `Testfall.teststeg` (Text): Steg för steg för utförande.
- `Testfall.forvantat_resultat` (Text).

### 3.11 Beslut (`BES`), Antagande (`ANT`) och Öppen Fråga (`OPF`)
- `Beslut.beslutsfattare` (Referens till Roll/Organ).
- `Beslut.datum` (Datum).
- `Beslut.motivering` (Text).
- `Antagande.kritikalitet` (Enum): `Hög`, `Medium`, `Låg`.
- `OppenFraga.ansvarig_utredare` (Referens till Roll).
- `OppenFraga.maldatum` (Datum).
