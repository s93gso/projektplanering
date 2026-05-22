# Genomgång: Skapa GitHub-projekt

Vi har skapat ett privat GitHub-arkiv (repository) kallat `projektplanering` och laddat upp filerna.

## Genomförda åtgärder

1. **Installation av verktyg:**
   - Git installerades på värddatorn via `winget`.
   - GitHub CLI (`gh`) installerades på värddatorn i användarskop (user scope) för att undvika administratörs-UAC-problem.
2. **Konfiguration & Inloggning:**
   - Användaren loggade in via `gh auth login` med HTTPS-protokollet.
   - Globalt Git-namn (`s93gso`) och e-postadress (`gunnar.sodersten@gmail.com`) bekräftades vara konfigurerade.
3. **Initiering och commit:**
   - Ett tomt lokalt Git-arkiv initierades i projektmappen `c:\Users\gunso745\OneDrive - Uppsala universitet\projektplanering`.
   - Filen `CLAUDE.md` (tidigare `nytt_projekt.md`) lades till och committades till branchen `main`.
4. **Publicering:**
   - Ett nytt privat GitHub-arkiv skapades på `https://github.com/s93gso/projektplanering` och koden pushades dit.

## Verifiering

- **GitHub Repository URL:** [https://github.com/s93gso/projektplanering](https://github.com/s93gso/projektplanering)
- **Status på push:** Branchen `main` spårar nu `origin/main` korrekt.
