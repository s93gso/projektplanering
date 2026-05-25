# Genomgång: Design- och Kravspecifikation för MVP

Vi har tagit fram en komplett design- och kravspecifikation för det AI-stötta projektplaneringssystemet baserat på de nya MVP-instruktionerna (förankringsstyrd insamlingsprocess med regelbaserad bedömningsmotor och HTML-output).

## Genomförda åtgärder

1. **Justerad planering:**
   - Uppdaterat [implementation_plan.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/implementation_plan.md) och [task.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/task.md) för att spegla de 15 leverablerna.
2. **Skapat och uppdaterat specifikationsdokument under `/docs/`:**
   - [01_vision_och_process.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/01_vision_och_process.md): Problemvision och den guidade MVP-processen i 11 steg (steg 0–10).
   - [02_anvandare.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/02_anvandare.md): Tre personas (projektledaren Karin, styrgruppsmedlemmen Olof, sakkunniga Anna) med tillhörande User Journeys.
   - [03_use_cases.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/03_use_cases.md): Detaljerade systemanvändningsfall för import, bearbetning, förankring, validering och förhandsgranskning.
   - [04_datamodell.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/04_datamodell.md): Domän- och informationsmodell för de 16 centrala objekten, relationer samt en analys av det grafbaserade angreppssättet.
   - [05_bedomningsmodell.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/05_bedomningsmodell.md): Specifikation för bedömningsmotorn med konkreta viktningar för fyllnadsgrad, kvalitet, förankring och spårbarhet.
   - [06_skisser.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/06_skisser.md): Designbeskrivning och inbäddning av gränssnittsskisser.
   - [07_kravspecifikation.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/07_kravspecifikation.md): Funktionella krav per modul och icke-funktionella krav (särskilt tillgänglighet enligt WCAG 2.2 AA).
   - [08_risker_och_antaganden.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/08_risker_och_antaganden.md): Riskregister för införandet samt projektantaganden.
   - [09_mvp_och_framtid.md](file:///c:/Users/gunso745/OneDrive - Uppsala universitet/projektplanering/docs/09_mvp_och_framtid.md): MVP-gränsdragning och framtida utveckling (Teams/SharePoint/Copilot och live-workshopstöd).
3. **Genererat och sparat gränssnittsskisser (Wireframes):**
   - Skapat tre trådskisser med UU-röd accentfärg:
     - `docs/img/project_dashboard.png` (Projektöversikt och tidslinje)
     - `docs/img/artifact_workspace.png` (Arbetsyta för risker med riskmatris och AI-co-pilot)
     - `docs/img/html_preview.png` (Dokumentförhandsgranskning och mognadspoäng)
4. **Git- & GitHub-flöde:**
   - Arbetet har gjorts på branchen `plan/feat/new-instructions-scope`.
   - Skapat PR #3 på GitHub, mergat den till `main` och tagit bort featurebranchen.
   - Lokala `main` är synkad och alla ändringar ligger nu på GitHub.

## Verifiering

Alla 15 leverabler från de nya instruktionerna är fullständigt adresserade i dokumenten. Ingen kod eller låsande teknikbeslut har tagits, vilket lämnar designen öppen för framtida implementationsval.
