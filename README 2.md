# Daglig

Simpel habit- og fitness-tracker: vaner, kalorier (indtag og forbrænding), GPS-ruter til gang og løb samt skridt.

Alt gemmes lokalt i browseren (localStorage). Der er ingen server.

## Udgiv med GitHub Pages
1. Opret et nyt repository på GitHub.
2. Upload `index.html` og `README.md`.
3. Gå til Settings → Pages → Branch: `main` / `(root)` → Save.
4. Efter et minut ligger appen på `https://DITBRUGERNAVN.github.io/REPONAVN/`.

GPS kræver HTTPS og tilladelse til lokation. Det får du automatisk med GitHub Pages.

## Begrænsninger uden Claude
- Venner og challenges kræver en delt database. Her kan man fx bruge Firebase eller Supabase.
- Claude-vennen kræver en server, der kalder Claude API med en hemmelig nøgle. Læg aldrig nøglen i `index.html`.
