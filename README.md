# 🌿 Kultiv

Fermenteringsapp som PWA – fungerer som mobilapp på iPhone og Android.

## Last opp til GitHub + Netlify

1. Opprett nytt repository på [github.com/new](https://github.com/new)
2. Last opp alle filene i denne mappen
3. Gå til [netlify.com](https://netlify.com) → "Add new site" → "Import from Git"
4. Velg repoet ditt, root som publish directory, og deploy

## Installer som app på telefonen

**iPhone:** Åpne siden i Safari → Del-knappen → "Legg til på hjemskjerm"  
**Android:** Åpne i Chrome → menyknappen → "Legg til på startskjermen"

## Filer

| Fil | Beskrivelse |
|-----|-------------|
| `index.html` | Hele appen |
| `manifest.json` | PWA-konfig (navn, farger, ikoner) |
| `sw.js` | Service worker for offline-støtte |
| `icons/` | App-ikoner (legg til egne PNG-filer) |

## Ikoner

Legg to PNG-filer i `icons/`-mappen:
- `icon-192.png` (192×192 px)
- `icon-512.png` (512×512 px)

Du kan generere dem gratis på [realfavicongenerator.net](https://realfavicongenerator.net) eller [pwabuilder.com](https://pwabuilder.com).
