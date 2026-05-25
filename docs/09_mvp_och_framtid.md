# MVP-avgränsning och Framtida Vidareutveckling

Detta dokument definierar omfattningen för det AI-stötta projektplaneringssystemets MVP (Minimum Viable Product) samt presenterar en färdplan (roadmap) för framtida vidareutveckling.

---

## 1. MVP-avgränsning (In Scope / Out of Scope)

För att säkerställa en snabb utveckling och hög tillförlitlighet fokuserar MVP:n på en förankringsstyrd insamlingsprocess med tillgängliga HTML-mallar som resultat.

| Funktion / Modul | Ingår i MVP (In Scope) | Ingår ej i MVP (Out of Scope) |
| :--- | :--- | :--- |
| **Inmatning** | Guidade formulär, import av ostrukturerat direktiv (PDF/text/HTML). | Röstinspelning, realtidslyssning av fysiska eller digitala möten. |
| **Datamodell** | Relationell artefaktmodell (graf av 16 noder) med metadata och relationslänkar. | Fullskalig grafdatabas (enkel relationsdatabas i SQL/NoSQL räcker för MVP). |
| **AI-Stöd** | Extraktion av grunddata, omformuleringsförslag (t.ex. SMART-mål), förslag på riskåtgärder. | Multi-agent-arkitektur, autonom projektplanering utan mänskliga val. |
| **Kvalitetssäkring** | Regelbaserad bedömningsmotor för mognad, spårbarhets- och konsistenskontroll (Gap-analys). | Automatisk korrigering av fel i projektgrafen utan användargodkännande. |
| **Förankring** | E-postbaserad notislänk för en-klicks-godkännande per roll (PL, Styrgrupp, Sakkunnig). | Integrerad chatt, elektronisk ID-signering (t.ex. BankID, UU-gemensam e-signering). |
| **Output** | Interaktiv förhandsgranskning (HTML-preview) och export till statisk HTML-fil (WCAG 2.2 AA). | Direktgenerering av Word-dokument (.docx) eller PDF-rapporter. |
| **Integrationer** | UU:s centrala inloggning (Single Sign-On). | Microsoft Teams, SharePoint, Microsoft 365 Copilot, GitHub. |

---

## 2. Färdplan för framtida vidareutveckling (Roadmap)

Efter att MVP-versionen har utvärderats och etablerats föreslås följande utvecklingsetapper:

```
┌────────────────────────────────┐
│   Etapp 1: MVP (Nuvarande spec)│ -> Guidad insamling, regelmotor & HTML-mallar
└───────────────┬────────────────┘
                ▼
┌────────────────────────────────┐
│   Etapp 2: Integration & Export│ -> DOCX-export, SharePoint & Teams-tabbar
└───────────────┬────────────────┘
                ▼
┌────────────────────────────────┐
│   Etapp 3: Realtids-workshops  │ -> Röst-till-text, live-puffar på skärmen
└───────────────┬────────────────┘
                ▼
┌────────────────────────────────┐
│   Etapp 4: Agent-ekosystem     │ -> Multi-agent-analys, Copilot-pluggar
└────────────────────────────────┘
```

### Etapp 2: Utökad integration och export
- **DOCX/PDF-generering:** Lägg till stöd för att konverterar HTML-mallarna direkt till Word-filer (.docx) och PDF-dokument formaterade enligt Uppsala universitets officiella layout- och grafiska riktlinjer.
- **SharePoint-integration:** Möjliggör automatisk publicering och versionshantering av projektplanen direkt på projektets gemensamma samarbetsyta i SharePoint.
- **Teams-app:** Paketera systemet som en Microsoft Teams-flik så att projektgruppen kan komma åt och redigera projektmodellen direkt i sitt Teams-team.

### Etapp 3: Realtidsmetodstöd under workshops
- **Mötesavlyssning:** Lägg till stöd för röst-till-text som passivt lyssnar på diskussionen under en workshop (fysisk mikrofon i rummet eller via digitalt Teams-möte) och identifierar när deltagare diskuterar risker, behov eller mål.
- **Live-puffar (Proaktiv intervention):** Systemet skickar textbaserade meddelanden till workshopledarens skärm för att varna om deltagarna diskuterar saker utanför direktivets avgränsningar eller glömmer att tilldela en riskägare.

### Etapp 4: Multi-agent-arkitektur och Copilot-ekosystem
- **Specialiserade AI-agenter:** Implementera en agentarkitektur där olika specialiserade AI-agenter analyserar projektgrafen ur olika perspektiv (t.ex. en *Risk-agent* som letar efter dolda projektberoenden, en *Tillgänglighets-agent* som granskar WCAG-krav på use cases, samt en *Kommunikations-agent*).
- **M365 Copilot-plugg:** Integrera systemet med universitetets övriga Copilot-licenser så att verktyget kan läsa information från historiska projektrapporter i UU:s dokumentarkiv för att förbättra riskanalyser och resursuppskattningar.
