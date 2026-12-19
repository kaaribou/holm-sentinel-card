# Changelog

## 1.2.0
- **Action au toucher et à l'appui long** ([#1](https://github.com/kaaribou/holm-sentinel-card/issues/1)) : options `tap_action` (par défaut `device`, la page de l'appareil) et `hold_action` (par défaut `more-info`, la fiche de l'entité), valeurs `device`, `more-info` ou `none` ; le format d'action de Home Assistant (`{ action: … }`, y compris `navigate`) est accepté. Nouvelle section *Actions* dans l'éditeur, traduite dans les 8 langues.

## 1.1.0
- **8 langues** : français, anglais, allemand, espagnol, italien, néerlandais, portugais et polonais, pour la carte et son éditeur visuel. Elle suit la langue du profil Home Assistant (anglais si la langue n'est pas traduite) ; nouvelle option `language`, aussi réglable dans l'éditeur.
- README en anglais (`README.en.md`).

## 1.0.2
- Première publication sur GitHub, compatible HACS.
- Lecture des données de Battery Sentinel Plus (seuils par appareil, type et nombre de piles, dernier remplacement, appareils injoignables, alertes en pause, appareils ignorés).
- Lignes colorées animées (apparition en cascade, jauge, alerte qui pulse), liste repliable, bouton d'actualisation.
- Un toucher sur une ligne ouvre la page de l'appareil.
- Repli automatique sur les batteries de Home Assistant si Sentinel n'est pas disponible.
- Éditeur visuel complet.
