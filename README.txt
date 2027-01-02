POKEFIT VERSION 6 – PWA PACKAGE

Contents
- index.html: latest supplied PokeFit application, with standalone browser storage and PWA registration
- manifest.webmanifest: installable PWA metadata
- sw.js: basic app-shell offline cache
- icons/: application icons

Publishing to the existing GitHub Pages repository
1. Extract this ZIP.
2. Open https://github.com/weaverexperience-blip/pokefit
3. Choose Add file > Upload files.
4. Upload the CONTENTS of this folder to the repository root (not the folder itself).
5. Replace existing files, especially index.html, manifest.webmanifest and sw.js.
6. Commit to main. Keep the icons folder and its contents.
7. Wait for GitHub Pages to deploy, then open https://weaverexperience-blip.github.io/pokefit/.

Data and privacy
- Profile and tracking data are stored in browser localStorage under the existing key pokefit-v2, to preserve data already stored by the prior PokeFit release on the same browser/origin.
- No cloud sync is used. Data does not automatically sync between devices.
- Do not put personal health data in the public GitHub repository.
- The app-shell cache is versioned v6. Browser storage is separate from the service-worker cache.
