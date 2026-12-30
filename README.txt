POKEFIT – GENERIC PWA PACKAGE
=============================

This package is based on the latest uploaded PokeFit(3).html.

CONTENTS
- index.html: PokeFit application
- manifest.webmanifest: installable web app settings
- sw.js: basic offline cache
- icons/: app icons

IMPORTANT
- This version starts with an empty profile and empty tracking history.
- It uses a new browser storage key (pokefit-v3), so it does not import older PokeFit browser data.
- Existing data in your old browser storage is not deleted; it is simply not read by this version.
- The app stores data locally in each browser/device. It does not sync between devices.
- Calendar reminders are downloaded as a standard .ics file. You must import that file into your phone calendar and enable calendar notifications.
- The app must be hosted over HTTPS for PWA installation and service-worker offline support.

PUBLISHING
Upload the contents of this folder to an HTTPS static host. Keep the folder structure intact.
Then open the hosted URL on Android Chrome and choose Install app / Add to Home screen.
On iPhone, open the URL in Safari, tap Share, then Add to Home Screen.

This is an installable web app (PWA), not a native APK or App Store package.
