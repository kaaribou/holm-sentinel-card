# 🔋 HOLM Sentinel Card

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/)
![Version](https://img.shields.io/github/v/release/kaaribou/holm-sentinel-card)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.1%2B-03a9f4)

[🇫🇷 Français](README.md) · 🇬🇧 English

**Every battery in the house at a glance: the ones to replace in red, the ones to watch in orange, the rest in green.**

HOLM Sentinel Card shows the status of all your batteries in a clear, animated card, from **Home Assistant's battery entities**. You can add, battery by battery, the battery type, the last replacement date, its own alert threshold or a note.

> ✨ **Zero YAML.** Add the card from the card picker: it finds the house's batteries on its own, and every setting is in the visual editor.

### At a glance

- 🚦 **Readable at once**: red rows (replace), orange (watch), green (OK) and grey (unreachable device), sorted from the most urgent to the fullest.
- 📊 **Summary**: "47 batteries tracked — 6 to watch · 2 unreachable".
- 🔋 **Per-battery settings** (optional): battery type (CR2032, AAA ×2…), last replacement date, own alert threshold, note on hover, or "ignore".
- 🏠 **Room**: the device's area in Home Assistant.
- 📡 **Unreachable**: devices that stopped answering show up with how long ago.
- 👆 **Clickable**: a tap opens the device page, a long press its more-info dialog; both can be changed.
- 🎞️ **Animated**: cascading entrance, gauge filling under each row, pulsing red alert, a "Show the other batteries" list that unfolds.
- ⚡ **Live**: everything follows Home Assistant states in real time.

| Overview | Unfolded list |
|---|---|
| ![Overview](docs/images/apercu.png) | ![Unfolded list](docs/images/deplie.png) |

*Fake data. Screenshots in French — the card follows the language of your Home Assistant profile.*

### 🆕 What's new in 2.0.0

- 🔁 **The card now relies on Home Assistant only** (HACS review): it no longer connects to the Battery Sentinel Plus add-on. Levels come from battery entities, the room from Home Assistant's registry, and the battery type, last replacement, per-device alert threshold, note and "ignore" are now set **in the card** (**Per-battery settings** in the editor, `batteries` option). See [Per-battery settings](#per-battery-settings).
- Red and orange thresholds: 10% and 25% by default, adjustable in the card.
- The ↻ button is gone: everything is live. So is the "Source" line at the bottom of the card.
- ⚠️ **If you used the Battery Sentinel Plus information** (battery type, replacement, per-device thresholds, ignored devices): fill it in once in **Per-battery settings**. The `addon` option no longer exists.

### What's new in 1.2.0

- 👆 **Tap and long-press action** ([#1](https://github.com/kaaribou/holm-sentinel-card/issues/1)): each row can open **the device page**, **the entity dialog** (more-info) or nothing. See [Tap and long press](#tap-and-long-press).

### What's new in 1.1.0

- 🌍 **The card speaks 8 languages**: French, English, German, Spanish, Italian, Dutch, Portuguese and Polish, editor included. It follows your Home Assistant profile language (English if not translated); `language` option to force it.

---

## Requirements

- **Home Assistant 2025.1** or newer.
- **Battery** entities (`battery` device class): most integrations (Zigbee2MQTT, ZHA, Z-Wave, Bluetooth…) create one for each battery-powered device.

No add-on needed.

---

## Installation

### With HACS (recommended)

1. HACS → ⋮ menu → **Custom repositories**.
2. Add `https://github.com/kaaribou/holm-sentinel-card`, category **Dashboard** (*Plugin*).
3. Search for **HOLM Sentinel Card** → **Download**.
4. Reload the page (Ctrl + F5).

### Manually

1. Copy `dist/holm-sentinel-card.js` to `config/www/community/holm-sentinel-card/`.
2. **Settings → Dashboards → ⋮ → Resources → Add**: `/local/community/holm-sentinel-card/holm-sentinel-card.js`, type **JavaScript module**.
3. Reload the page.

---

## Usage

Add the **HOLM Batteries (Sentinel)** card from the card picker. That's it.

```yaml
type: custom:holm-sentinel-card
```

### Colours and thresholds

| Row | When |
|---|---|
| 🔴 Red | level below the **red threshold** (10% by default) |
| 🟠 Orange | level below the **orange threshold** (25% by default) **or** below the alert threshold set for that battery |
| ⚪ Grey | unreachable device (unavailable or unknown), with how long ago |
| 🟢 Green | all good |

A binary battery sensor ("low" / "OK") shows red when it reports a low battery.

Both thresholds are set in the editor, **Filters and thresholds** section.

### Per-battery settings

Home Assistant gives each battery's level, but not its type or when it was replaced. In the editor's **Per-battery settings** section (`batteries` option), add one entry per battery you want to complete:

| Field | YAML | What it changes on the card |
|---|---|---|
| Battery | `entity` | the battery entity (required) |
| Battery type | `type` | label on the right of the row (`CR2032`, `AA`…), if **Battery type** is ticked |
| Quantity | `quantity` | added to the label (`AAA ×2`) |
| Last replacement | `replaced` | "Replaced 3 months ago" under the name, if **Last replacement** is ticked |
| Alert threshold for this battery | `threshold` | the row turns orange below this level, even above the general orange threshold |
| Note | `notes` | text shown when hovering the row |
| Ignore this battery | `ignore` | the battery no longer shows (if **Hide ignored batteries** is ticked) |

```yaml
type: custom:holm-sentinel-card
show_replaced: true
batteries:
  - entity: sensor.living_room_remote_battery
    type: AAA
    quantity: 2
    replaced: "2026-06-01"
    notes: Under the TV
  - entity: sensor.door_sensor_battery
    type: CR2032
    threshold: 40
  - entity: sensor.old_sensor_battery
    ignore: true
```

---

## Tap and long press

Each row reacts to a **tap** and a **long press** (½ second). In the editor, **Actions** section:

| Choice | YAML | Effect |
|---|---|---|
| Device page | `device` | opens the device page in Settings → Devices (administrators only); if the battery has no device, opens its more-info dialog |
| Entity dialog (more-info) | `more-info` | opens the battery entity's dialog (level, history), available to every user |
| Nothing | `none` | the row doesn't react |

```yaml
type: custom:holm-sentinel-card
tap_action: more-info   # tap → entity dialog
hold_action: device     # long press → device page
```

Home Assistant's action format is accepted too: `tap_action: { action: more-info }`, `{ action: none }` or `{ action: navigate, navigation_path: /lovelace/batteries }`.

---

## Options

| Option | Description | Default |
|---|---|---|
| `language` | Language: `fr`, `en`, `de`, `es`, `it`, `nl`, `pt`, `pl` | the profile's |
| `title` / `emoji` | Title and emoji | `Battery status` (in the card's language) / 🔋 |
| `max_items` | Batteries shown before “Show the others” | `10` |
| `show_type` | Battery type label (per-battery settings) | `true` |
| `show_bar` | Animated gauge under each row | `true` |
| `show_area` | Device room (Home Assistant area) | `false` |
| `show_replaced` | Last replacement date (per-battery settings) | `false` |
| `show_unavailable` | Unreachable devices | `true` |
| `show_ok` | Healthy batteries | `true` |
| `hide_ignored` | Hide batteries set to "Ignore" (per-battery settings) | `true` |
| `hide_browser` | Hide browser batteries (Browser Mod) | `true` |
| `red_threshold` / `yellow_threshold` | Red and orange thresholds (%) | `10` / `25` |
| `exclude` | Entities never to show | — |
| `batteries` | Per-battery settings: `entity`, `type`, `quantity`, `replaced`, `threshold`, `notes`, `ignore` (see [Per-battery settings](#per-battery-settings)) | — |
| `tap_action` | Tap action: `device`, `more-info`, `none` | `device` |
| `hold_action` | Long-press action: `device`, `more-info`, `none` | `more-info` |

```yaml
type: custom:holm-sentinel-card
title: Batteries to watch
max_items: 8
show_area: true
show_replaced: true
show_ok: false
exclude:
  - sensor.phone_battery_level
```

---

## FAQ / troubleshooting

| Problem | Solution |
|---|---|
| A device doesn't show | Its battery entity may be hidden in Home Assistant, set to "Ignore" in the per-battery settings, excluded in the card, or it's a browser battery (`hide_browser` option). Also check that the entity has the `battery` device class. |
| No battery type or replacement date since 2.0.0 | This information came from the Battery Sentinel Plus add-on: fill it in **Per-battery settings**. |
| Tapping doesn't open the device page | The devices page is part of Home Assistant settings: it is reserved for administrator accounts. For other accounts, set `tap_action: more-info`. |
| Phones and tablets in the list | Add them to `exclude`, or tick "Ignore this battery" in the per-battery settings. |
| The card is not in my language | Set `language` in the card, or open an issue to suggest a translation. |
| The new version doesn't show | Clear the cache (Ctrl + F5, or “Reload resources” in the mobile app). |

---

## Say thanks?

Like the card? You can buy me a beer 🍺

[![Buy me a beer](https://img.shields.io/badge/Buy_me_a_beer-PayPal-0070ba?logo=paypal&logoColor=white)](https://paypal.me/kaaribou)

---

## License

Code: **MIT** license — © kaaribou. See the [CHANGELOG](CHANGELOG.md) (in French).

Part of **HOLM — Home Orchestration & Living Management**: smart management and orchestration of the home.

Other projects: [Carburant HOLM](https://github.com/kaaribou/carburant-holm) · [Climat HOLM](https://github.com/kaaribou/climat-holm) · [Volets HOLM](https://github.com/kaaribou/volets-holm) · [HOLM HP/HC](https://github.com/kaaribou/holm-tarif) · [HOLM Lektrico](https://github.com/kaaribou/lektrico-holm) · [HOLM LaMetric](https://github.com/kaaribou/lametric-holm) · [HOLM My Menu](https://github.com/kaaribou/holm-mymenu) · [HOLM Cars](https://github.com/kaaribou/holm-cars) · [HOLM GitHub](https://github.com/kaaribou/github-holm) · [HOLM Navbar Card](https://github.com/kaaribou/holm-navbar-card) · [HOLM Climate Card](https://github.com/kaaribou/climate-card-holm) · [HOLM Music Card](https://github.com/kaaribou/holm-music-card) · [HOLM Energy Cards](https://github.com/kaaribou/holm-energy-cards) · [HOLM Power Flow Card](https://github.com/kaaribou/holm-power-flow-card) · [HOLM Ecojoko Card](https://github.com/kaaribou/holm-ecojoko-card) · [HOLM Runtime Card](https://github.com/kaaribou/holm-runtime-card) · [HOLM Covers Card](https://github.com/kaaribou/holm-covers-card) · [HOLM Floor Card](https://github.com/kaaribou/holm-floor-card) · [HOLM Radiator Card](https://github.com/kaaribou/holm-radiator-card) · [HOLM Security Card](https://github.com/kaaribou/holm-security-card) · [HOLM Recordings Card](https://github.com/kaaribou/holm-recordings-card) · [HOLM Smoke Card](https://github.com/kaaribou/holm-smoke-card) · [HOLM Family Card](https://github.com/kaaribou/holm-family-card) · [HOLM Govee Light Card](https://github.com/kaaribou/holm-govee-light-card) · [HOLM Leapmotor Card](https://github.com/kaaribou/holm-leapmotor-card).
