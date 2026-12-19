# 🔋 HOLM Sentinel Card

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/)
![Version](https://img.shields.io/github/v/release/kaaribou/holm-sentinel-card)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.1%2B-03a9f4)

🇫🇷 Français · [🇬🇧 English](README.en.md)

**Toutes les piles de la maison en un coup d'œil : celles à changer en rouge, celles à surveiller en orange, le reste en vert.**

HOLM Sentinel Card affiche l'état de toutes vos batteries dans une carte claire et animée, alimentée par l'add-on **[Battery Sentinel Plus](https://github.com/smcneece/battery-sentinel)**. Elle reprend ses réglages (seuils par appareil, type de pile, dernier remplacement, appareils ignorés ou en pause) et affiche les niveaux **en direct**. Un toucher sur une ligne ouvre directement **la page de l'appareil** concerné.

> ✨ **Zéro YAML.** On ajoute la carte depuis le sélecteur de cartes : elle trouve Sentinel toute seule, et tous ses réglages se font dans l'éditeur visuel.

### En bref

- 🚦 **Lisible immédiatement** : lignes rouges (à changer), orange (à surveiller), vertes (OK) et grises (appareil injoignable), triées de la plus urgente à la plus pleine.
- 📊 **Résumé** : « 47 batteries suivies — 6 à surveiller · 2 injoignables ».
- 🔋 **Infos de Sentinel** : type de pile (CR2032, AAA ×2…), seuil d'alerte propre à chaque appareil, date du dernier remplacement, appareils en pause 🔕, appareils ignorés masqués.
- 📡 **Injoignables** : les appareils qui ne répondent plus apparaissent avec depuis quand.
- 👆 **Cliquable** : un toucher ouvre la page de l'appareil, un appui long sa fiche (more-info) ; les deux se règlent.
- 🎞️ **Animée** : apparition en cascade, jauge qui se remplit sous chaque ligne, alerte rouge qui pulse, liste « Voir les autres batteries » qui se déplie.
- ⚡ **En direct** : niveaux mis à jour en temps réel, réglages de Sentinel relus toutes les 5 minutes (bouton ↻ pour forcer).
- 🛟 **Toujours utile** : sans Sentinel, la carte affiche les batteries de Home Assistant.

| Aperçu | Liste dépliée |
|---|---|
| ![Aperçu](docs/images/apercu.png) | ![Liste dépliée](docs/images/deplie.png) |


### 🆕 Nouveautés de la 1.2.0

- 👆 **Action au toucher et à l'appui long** ([#1](https://github.com/kaaribou/holm-sentinel-card/issues/1)) : chaque ligne peut ouvrir **la page de l'appareil**, **la fiche de l'entité** (more-info) ou **rien**. Par défaut, le toucher ouvre la page de l'appareil (comme avant) et l'appui long la fiche de l'entité. Section **Actions** de l'éditeur, ou `tap_action` / `hold_action` en YAML. Voir [Toucher et appui long](#toucher-et-appui-long).

### Nouveautés de la 1.1.0

- 🌍 **La carte parle 8 langues** : français, anglais, allemand, espagnol, italien, néerlandais, portugais et polonais, éditeur compris. Elle suit la langue de votre profil Home Assistant (anglais si votre langue n'est pas traduite) ; l'option `language` permet d'en imposer une.

---

## Prérequis

> [!IMPORTANT]
> Pour profiter des infos de Sentinel (seuils, type de pile, remplacement, injoignables), il faut :
> - **Home Assistant OS ou Supervised** (les add-ons nécessitent le Supervisor) ;
> - l'add-on **[Battery Sentinel Plus](https://github.com/smcneece/battery-sentinel)** installé et **démarré**.
>
> Sans Sentinel, la carte fonctionne quand même avec toutes les entités « batterie » de Home Assistant, sans ces informations supplémentaires.

La carte lit les données de Sentinel **via Home Assistant** (l'accès intégré de l'add-on) : rien à ouvrir sur le réseau, aucune adresse ni clé à saisir, et ça fonctionne en HTTPS comme depuis l'extérieur.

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
| 🔴 Rouge | niveau sous le **seuil rouge** (Sentinel : 10 % par défaut) |
| 🟠 Orange | niveau sous le **seuil orange** (Sentinel : 25 % par défaut) **ou** sous le seuil d'alerte réglé pour cet appareil dans Sentinel |
| ⚪ Gris | appareil injoignable (indisponible ou inconnu) |
| 🟢 Vert | tout va bien |

Les seuils suivent les réglages de couleurs de Sentinel ; vous pouvez les remplacer dans la carte.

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
| `show_type` | Étiquette du type de pile | `true` |
| `show_bar` | Jauge animée sous chaque ligne | `true` |
| `show_area` | Pièce de l'appareil | `false` |
| `show_replaced` | Date du dernier remplacement | `false` |
| `show_unavailable` | Appareils injoignables | `true` |
| `show_ok` | Batteries en bon état | `true` |
| `hide_ignored` | Masquer les appareils réglés sur « Ignorer » dans Sentinel | `true` |
| `hide_browser` | Masquer les batteries de navigateurs (Browser Mod) | `true` |
| `red_threshold` / `yellow_threshold` | Seuils personnalisés (%) | ceux de Sentinel |
| `exclude` | Entités à ne jamais afficher | — |
| `tap_action` | Action au toucher : `device`, `more-info`, `none` | `device` |
| `hold_action` | Action à l'appui long : `device`, `more-info`, `none` | `more-info` |
| `addon` | Identifiant de l'add-on si différent | détection automatique |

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
| « Source : Home Assistant » au lieu de « Battery Sentinel » | L'add-on n'est pas démarré ou n'est pas installé. Démarrez-le puis touchez ↻. |
| Un appareil n'apparaît pas | Il est peut-être masqué ou réglé sur « Ignorer » dans Sentinel, exclu dans la carte, ou c'est une batterie de navigateur (option `hide_browser`). |
| Le toucher n'ouvre pas la page de l'appareil | La page des appareils fait partie des paramètres de Home Assistant : elle est réservée aux comptes administrateurs. Pour les autres comptes, réglez `tap_action: more-info`. |
| Téléphones et tablettes dans la liste | Ajoutez-les à `exclude`, ou réglez-les sur « Ignorer » dans Sentinel. |
| La nouvelle version ne s'affiche pas | Videz le cache (Ctrl + F5, ou « Recharger les ressources » dans l'application mobile). |

---

## Un petit merci ?

La carte vous plaît ? Vous pouvez m'offrir une bière 🍺

[![Offrez-moi une bière](https://img.shields.io/badge/Offrez--moi_une_bi%C3%A8re-PayPal-0070ba?logo=paypal&logoColor=white)](https://paypal.me/kaaribou)

---

## Crédits & licence

- Données : **[Battery Sentinel Plus](https://github.com/smcneece/battery-sentinel)** de smcneece, un projet indépendant (cette carte n'y est pas affiliée).
- Code : licence **MIT** — © kaaribou. Voir le [CHANGELOG](CHANGELOG.md).

Fait partie de la collection **HOLM** : [HOLM Navbar Card](https://github.com/kaaribou/holm-navbar-card) · [HOLM Music Card](https://github.com/kaaribou/holm-music-card) · [Carburant HOLM](https://github.com/kaaribou/carburant-holm).
