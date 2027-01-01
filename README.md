# 🔋 HOLM Sentinel Card

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/)
![Version](https://img.shields.io/github/v/release/kaaribou/holm-sentinel-card)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.1%2B-03a9f4)

🇫🇷 Français · [🇬🇧 English](README.en.md)

**Toutes les piles de la maison en un coup d'œil : celles à changer en rouge, celles à surveiller en orange, le reste en vert.**

HOLM Sentinel Card affiche l'état de toutes vos batteries dans une carte claire et animée, à partir des **entités « batterie » de Home Assistant**. Vous pouvez y ajouter, batterie par batterie, le type de pile, la date du dernier remplacement, un seuil d'alerte propre ou une note.

> ✨ **Zéro YAML.** On ajoute la carte depuis le sélecteur de cartes : elle trouve toute seule les batteries de la maison, et tous ses réglages se font dans l'éditeur visuel.

### En bref

- 🚦 **Lisible immédiatement** : lignes rouges (à changer), orange (à surveiller), vertes (OK) et grises (appareil injoignable), triées de la plus urgente à la plus pleine.
- 📊 **Résumé** : « 47 batteries suivies — 6 à surveiller · 2 injoignables ».
- 🔋 **Réglages par batterie** (facultatifs) : type de pile (CR2032, AAA ×2…), date du dernier remplacement, seuil d'alerte propre, note au survol, ou « ignorer ».
- 🏠 **Pièce** : celle de l'appareil dans Home Assistant.
- 📡 **Injoignables** : les appareils qui ne répondent plus apparaissent avec depuis quand.
- 👆 **Cliquable** : un toucher ouvre la page de l'appareil, un appui long sa fiche (more-info) ; les deux se règlent.
- 🎞️ **Animée** : apparition en cascade, jauge qui se remplit sous chaque ligne, alerte rouge qui pulse, liste « Voir les autres batteries » qui se déplie.
- ⚡ **En direct** : tout suit les états de Home Assistant en temps réel.

| Aperçu | Liste dépliée |
|---|---|
| ![Aperçu](docs/images/apercu.png) | ![Liste dépliée](docs/images/deplie.png) |

*Données fictives.*

### 🆕 Nouveautés de la 2.0.0

- 🔁 **La carte s'appuie uniquement sur Home Assistant** (relecture HACS) : elle ne se connecte plus à l'add-on Battery Sentinel Plus. Les niveaux viennent des entités « batterie », la pièce du registre de Home Assistant, et le type de pile, le dernier remplacement, le seuil d'alerte par appareil, la note et « ignorer » se règlent maintenant **dans la carte** (**Réglages par batterie** dans l'éditeur, option `batteries`). Voir [Réglages par batterie](#réglages-par-batterie).
- Seuils rouge et orange : 10 % et 25 % par défaut, réglables dans la carte.
- Le bouton ↻ disparaît : tout est en direct. La mention « Source » en bas de la carte aussi.
- ⚠️ **Si vous utilisiez les informations de Battery Sentinel Plus** (type de pile, remplacement, seuils par appareil, appareils ignorés) : renseignez-les une fois dans **Réglages par batterie**. L'option `addon` n'existe plus.

### Nouveautés de la 1.2.0

- 👆 **Action au toucher et à l'appui long** ([#1](https://github.com/kaaribou/holm-sentinel-card/issues/1)) : chaque ligne peut ouvrir **la page de l'appareil**, **la fiche de l'entité** (more-info) ou rien. Voir [Toucher et appui long](#toucher-et-appui-long).

### Nouveautés de la 1.1.0

- 🌍 **La carte parle 8 langues** : français, anglais, allemand, espagnol, italien, néerlandais, portugais et polonais, éditeur compris. Elle suit la langue de votre profil Home Assistant (anglais si la langue n'est pas traduite) ; option `language` pour la forcer.

---

## Prérequis

- **Home Assistant 2025.1** ou plus récent.
- Des entités **batterie** (classe d'appareil `battery`) : la plupart des intégrations (Zigbee2MQTT, ZHA, Z-Wave, Bluetooth…) en créent pour chaque appareil sur pile.

Aucun add-on n'est nécessaire.

---

## Installation

### Avec HACS (recommandé)

1. HACS → menu ⋮ → **Dépôts personnalisés**.
2. Ajoutez `https://github.com/kaaribou/holm-sentinel-card`, catégorie **Tableau de bord** (*Dashboard / Plugin*).
3. Recherchez **HOLM Sentinel Card** → **Télécharger**.
4. Rechargez la page (Ctrl + F5).

### Manuellement

1. Copiez `dist/holm-sentinel-card.js` dans `config/www/community/holm-sentinel-card/`.
2. **Paramètres → Tableaux de bord → ⋮ → Ressources → Ajouter** : `/local/community/holm-sentinel-card/holm-sentinel-card.js`, type **Module JavaScript**.
3. Rechargez la page.

---

## Utilisation

Ajoutez la carte **HOLM Batteries (Sentinel)** depuis le sélecteur de cartes. C'est tout.

```yaml
type: custom:holm-sentinel-card
```

### Couleurs et seuils

| Ligne | Quand |
|---|---|
| 🔴 Rouge | niveau sous le **seuil rouge** (10 % par défaut) |
| 🟠 Orange | niveau sous le **seuil orange** (25 % par défaut) **ou** sous le seuil d'alerte réglé pour cette batterie |
| ⚪ Gris | appareil injoignable (indisponible ou inconnu), avec depuis quand |
| 🟢 Vert | tout va bien |

Un capteur de batterie binaire (« faible » / « OK ») s'affiche en rouge quand il signale une pile faible.

Les deux seuils se règlent dans l'éditeur, section **Filtres et seuils**.

### Réglages par batterie

Home Assistant donne le niveau de chaque pile, mais pas son type ni la date de son remplacement. Section **Réglages par batterie** de l'éditeur (option `batteries`), ajoutez une entrée par batterie que vous voulez compléter :

| Champ | YAML | Ce que ça change sur la carte |
|---|---|---|
| Batterie | `entity` | l'entité batterie concernée (obligatoire) |
| Type de pile | `type` | étiquette à droite de la ligne (`CR2032`, `AA`…), si **Type de pile** est coché |
| Quantité | `quantity` | ajoutée à l'étiquette (`AAA ×2`) |
| Dernier remplacement | `replaced` | « Remplacée il y a 3 mois » sous le nom, si **Dernier remplacement** est coché |
| Seuil d'alerte de cette batterie | `threshold` | la ligne passe en orange sous ce niveau, même au-dessus du seuil orange général |
| Note | `notes` | texte affiché au survol de la ligne |
| Ignorer cette batterie | `ignore` | la batterie n'apparaît plus (si **Masquer les batteries ignorées** est coché) |

```yaml
type: custom:holm-sentinel-card
show_replaced: true
batteries:
  - entity: sensor.telecommande_salon_battery
    type: AAA
    quantity: 2
    replaced: "2026-06-01"
    notes: Sous la télé
  - entity: sensor.capteur_porte_battery
    type: CR2032
    threshold: 40
  - entity: sensor.vieux_capteur_battery
    ignore: true
```

---

## Toucher et appui long

Chaque ligne de la carte réagit au **toucher** et à l'**appui long** (½ seconde). Dans l'éditeur, section **Actions** :

| Choix | YAML | Effet |
|---|---|---|
| Page de l'appareil | `device` | ouvre la page de l'appareil dans Paramètres → Appareils (réservée aux administrateurs) ; si la batterie n'a pas d'appareil, ouvre sa fiche |
| Fiche de l'entité (more-info) | `more-info` | ouvre la fenêtre de l'entité batterie (niveau, historique), accessible à tous les utilisateurs |
| Rien | `none` | la ligne ne réagit pas |

```yaml
type: custom:holm-sentinel-card
tap_action: more-info   # toucher → fiche de l'entité
hold_action: device     # appui long → page de l'appareil
```

Le format d'action de Home Assistant est aussi accepté : `tap_action: { action: more-info }`, `{ action: none }` ou `{ action: navigate, navigation_path: /lovelace/batteries }`.

---

## Options

| Option | Description | Par défaut |
|---|---|---|
| `language` | Langue : `fr`, `en`, `de`, `es`, `it`, `nl`, `pt`, `pl` | celle du profil |
| `title` / `emoji` | Titre et émoji | `État des batteries` / 🔋 |
| `max_items` | Batteries affichées avant « Voir les autres » | `10` |
| `show_type` | Étiquette du type de pile (réglages par batterie) | `true` |
| `show_bar` | Jauge animée sous chaque ligne | `true` |
| `show_area` | Pièce de l'appareil (celle de Home Assistant) | `false` |
| `show_replaced` | Date du dernier remplacement (réglages par batterie) | `false` |
| `show_unavailable` | Appareils injoignables | `true` |
| `show_ok` | Batteries en bon état | `true` |
| `hide_ignored` | Masquer les batteries réglées sur « Ignorer » (réglages par batterie) | `true` |
| `hide_browser` | Masquer les batteries de navigateurs (Browser Mod) | `true` |
| `red_threshold` / `yellow_threshold` | Seuils rouge et orange (%) | `10` / `25` |
| `exclude` | Entités à ne jamais afficher | — |
| `batteries` | Réglages par batterie : `entity`, `type`, `quantity`, `replaced`, `threshold`, `notes`, `ignore` (voir [Réglages par batterie](#réglages-par-batterie)) | — |
| `tap_action` | Action au toucher : `device`, `more-info`, `none` | `device` |
| `hold_action` | Action à l'appui long : `device`, `more-info`, `none` | `more-info` |

```yaml
type: custom:holm-sentinel-card
title: Piles à surveiller
max_items: 8
show_area: true
show_replaced: true
show_ok: false
exclude:
  - sensor.telephone_battery_level
```

---

## FAQ / dépannage

| Problème | Solution |
|---|---|
| Un appareil n'apparaît pas | Son entité batterie est peut-être masquée dans Home Assistant, réglée sur « Ignorer » dans les réglages par batterie, exclue dans la carte, ou c'est une batterie de navigateur (option `hide_browser`). Vérifiez aussi que l'entité a bien la classe d'appareil `battery`. |
| Plus de type de pile ni de date de remplacement depuis la 2.0.0 | Ces informations venaient de l'add-on Battery Sentinel Plus : renseignez-les dans **Réglages par batterie**. |
| Le toucher n'ouvre pas la page de l'appareil | La page des appareils fait partie des paramètres de Home Assistant : elle est réservée aux comptes administrateurs. Pour les autres comptes, réglez `tap_action: more-info`. |
| Téléphones et tablettes dans la liste | Ajoutez-les à `exclude`, ou cochez « Ignorer cette batterie » dans les réglages par batterie. |
| La nouvelle version ne s'affiche pas | Videz le cache (Ctrl + F5, ou « Recharger les ressources » dans l'application mobile). |

---

## Un petit merci ?

La carte vous plaît ? Vous pouvez m'offrir une bière 🍺

[![Offrez-moi une bière](https://img.shields.io/badge/Offrez--moi_une_bi%C3%A8re-PayPal-0070ba?logo=paypal&logoColor=white)](https://paypal.me/kaaribou)

---

## Crédits & licence

- Nom et rendu inspirés de **[Battery Sentinel Plus](https://github.com/smcneece/battery-sentinel)** de smcneece, un projet indépendant (cette carte n'y est pas affiliée et n'en a pas besoin).
- Code : licence **MIT** — © kaaribou. Voir le [CHANGELOG](CHANGELOG.md).

Fait partie de la collection **HOLM** : [HOLM Navbar Card](https://github.com/kaaribou/holm-navbar-card) · [HOLM Music Card](https://github.com/kaaribou/holm-music-card) · [Carburant HOLM](https://github.com/kaaribou/carburant-holm).
