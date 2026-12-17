# Pointeur

La boîte à outils de l'assistant caméra : une web app installable (PWA) qui mélange un organiseur de tournage et des calculateurs techniques.

## Fonctions
- **Projets** : une page par tournage (date, lieu, config caméra, notes), check-list matériel par catégorie, équipe.
- **Données** : stockage et nombre de cartes selon le codec, la résolution, la cadence et le volume de rushes (débits ProRes Apple mis à l'échelle, ou débit libre).
- **Batteries** : autonomie selon la capacité des batteries et la consommation de la caméra et des accessoires.
- **Optique** : profondeur de champ, hyperfocale et angle de champ.

Les données sont enregistrées dans le navigateur (localStorage). L'appli fonctionne hors ligne une fois chargée (service worker `sw.js`).

## Fichiers
- `index.html` : toute l'appli (HTML, CSS, JS)
- `manifest.json` : nom, icônes, mode plein écran
- `sw.js` : cache hors ligne
- `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` : icônes

## Mettre en ligne
Le site doit être servi en HTTPS (par exemple GitHub Pages) pour être installable :
1. Activer GitHub Pages dans les réglages du dépôt.
2. Ouvrir https://adriencnlhub.github.io/Pointeur_audioV/ sur le téléphone.
3. iPhone : Partager → « Sur l'écran d'accueil ». Android : menu ⋮ → « Installer l'application ».

Après chaque mise à jour, changer `CACHE` dans `sw.js` (ex. `pointeur-v2`) pour que les téléphones récupèrent la nouvelle version.
