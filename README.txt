PokeFit v5 – PWA package

Files:
- index.html: latest PokeFit app supplied by the user, with generic browser calendar download.
- manifest.webmanifest: installable PWA metadata.
- sw.js: basic offline app-shell cache.
- icons/: application icons.

Deploy:
1. Upload the CONTENTS of this folder to the root of the existing GitHub repository.
2. Replace index.html, manifest.webmanifest and sw.js when prompted.
3. Upload the complete icons folder.
4. Commit changes to the main branch.
5. Wait for GitHub Pages to publish, then open https://weaverexperience-blip.github.io/pokefit/

Data:
This version uses localStorage key pokefit-v5 and does not import older PokeFit data.
Data remains on each device/browser and is not synchronised.
