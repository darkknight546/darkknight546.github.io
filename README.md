# darkknight546.github.io

The root of https://darkknight546.github.io/. The game itself is in the
[Cabin-Fever](https://github.com/darkknight546/Cabin-Fever) repository and plays at
https://darkknight546.github.io/Cabin-Fever/.

This repository exists for one file. The Cabin Fever app on the Meta Horizon Store opens the
website in VR only if the headset can confirm that the app and the website belong together, and
it looks for that proof at the root of the site:
https://darkknight546.github.io/.well-known/assetlinks.json

- `.well-known/assetlinks.json` names the app (`io.github.darkknight546.cabinfever`) and the
  SHA-256 fingerprint of the key it is signed with. Don't change it: if it stops matching the
  app's signing key, the app stops opening.
- `.nojekyll` makes GitHub Pages publish the `.well-known` folder (Jekyll would skip it).
- `index.html` sends anyone who opens the bare address to the game.

GitHub Pages publishes this from Settings > Pages: "Deploy from a branch", branch `main`,
folder `/ (root)`. A copy of these files is kept in Cabin-Fever under `store/user-site/`.
