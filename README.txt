POKEFIT VERSION 7 – GENERIC PWA PACKAGE

Based on the latest uploaded pokefit(7).html.

CONTENTS
- index.html: PokeFit application
- manifest.webmanifest: installable web app settings
- sw.js: basic offline app-shell cache
- icons/: PokeFit app icons in the green and warm-gold visual theme

DEPLOYMENT
Upload the CONTENTS of this folder to the root of the existing GitHub repository:
https://github.com/weaverexperience-blip/pokefit
Replace index.html, manifest.webmanifest and sw.js, and upload/replace the icons folder. Commit to main. GitHub Pages settings do not need to change.

DATA
The application continues to use the existing localStorage key "pokefit-v2" so data already saved in the same browser profile can carry forward. Data remains local to each browser/device and is not synchronised. Do not put personal health data in the public GitHub repository.

PROFILE PERSISTENCE
The profile save action now explicitly writes to localStorage before re-rendering. Browser storage must be enabled; private browsing or restrictive browser settings can prevent persistence.

REMINDERS
Calendar reminders are generated as a standard .ics file using browser download functionality. They must be imported into the phone calendar and notifications enabled there.

ICON
The icon uses the PokeFit visual direction: a gentle finger tap with ripple arcs, deep green, leaf green and warm golden accents.
