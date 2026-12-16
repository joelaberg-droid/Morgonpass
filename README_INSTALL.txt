MORGONPASS – INSTALLATION PÅ IPHONE

Detta är en PWA (Progressive Web App). För full funktion, inklusive Wake Lock och stabil lagring,
måste mappen publiceras på HTTPS. En lokal fil räcker inte.

Snabbaste sättet:
1. Ladda upp hela denna mapp till Netlify Drop, Cloudflare Pages eller GitHub Pages.
2. Öppna HTTPS-adressen i Safari på iPhone.
3. Tryck Dela -> Lägg till på hemskärmen.
4. Öppna därefter Morgonpass från hemskärmen.

Appen innehåller:
- Offline-stöd efter första laddningen
- Autosparning efter varje ändring
- IndexedDB + localStorage-reserv
- Setlogg/reps
- Historik
- Bilder och utförande
- Wake Lock när iOS/Safari tillåter det i installerad HTTPS-app
