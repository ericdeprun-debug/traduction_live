# Traducteur vocal live → français

Page web installable (PWA) : le micro écoute une personne parler dans une autre langue, la page traduit et lit la traduction en français à voix haute.

## Mettre en ligne sur GitHub Pages
1. Créez un dépôt GitHub (public) et envoyez-y **tous** les fichiers de ce dossier, à la racine : `index.html`, `manifest.json`, `sw.js`, `icons/`.
2. Dans le dépôt : **Settings → Pages → Build and deployment → Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
3. Après une minute, la page est disponible sur `https://VOTRE-NOM.github.io/NOM-DU-DEPOT/` (HTTPS obligatoire pour le micro).

## Ajouter à l’écran d’accueil de l’iPhone
1. Ouvrez l’adresse ci-dessus **dans Safari**.
2. Touchez le bouton Partager, puis **Sur l’écran d’accueil**, puis **Ajouter**.

## Notes
- Sur Chrome (ordinateur), la traduction se fait sur l’appareil. Sur iPhone et ailleurs, elle passe par un service de traduction en ligne, qui reçoit le texte reconnu.
- La reconnaissance vocale iPhone peut ne pas fonctionner une fois la page lancée depuis l’écran d’accueil. Si le micro est refusé, utilisez la page directement dans Safari.
- Utilisez un casque pour éviter que le micro ne capte la voix française.
