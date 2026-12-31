POKEFIT — PWA PACKAGE (VERSION 4)
=================================

FILES
- index.html: latest PokeFit application based on the HTML supplied on 31 Dec 2026.
- manifest.webmanifest: installable web app settings.
- sw.js: basic offline app-shell cache.
- icons/: app icons for Android and iPhone.

UPLOAD TO THE EXISTING GITHUB REPOSITORY
1. Open https://github.com/weaverexperience-blip/pokefit
2. Choose Add file > Upload files.
3. Upload the CONTENTS of this folder (index.html, manifest.webmanifest, sw.js, icons folder).
   Do not upload the enclosing PokeFit-4-PWA folder.
4. Commit changes to the main branch.
5. GitHub Pages should redeploy automatically. Wait a few minutes.
6. Open https://weaverexperience-blip.github.io/pokefit/ and refresh.

DATA NOTE
- This version uses a new local storage key (pokefit-v4), so it starts with a blank profile and blank tracking history rather than importing earlier PokeFit browser data.
- Older data stored under previous keys is not automatically deleted from the device; it is simply not read by this version.
- Data is local to each browser/device and is not synchronised or backed up.
- Do not put personal health records or secrets in the public GitHub repository.

REMINDERS
- The calendar button creates a standard .ics file using browser APIs; there is no Claude dependency.
- After downloading, open/share the .ics file and add its events to your phone calendar.
- PWA reminders are calendar events, not background push notifications from PokeFit.

OFFLINE
- The service worker caches the app shell. First open the app while online to install/update the cache.
