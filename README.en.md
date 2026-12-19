# 🔋 HOLM Sentinel Card

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/)
![Version](https://img.shields.io/github/v/release/kaaribou/holm-sentinel-card)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.1%2B-03a9f4)

[🇫🇷 Français](README.md) · 🇬🇧 English

**Every battery in the house at a glance: the ones to replace in red, the ones to watch in orange, the rest in green.**

HOLM Sentinel Card shows the status of all your batteries in a clear, animated card, powered by the **[Battery Sentinel Plus](https://github.com/smcneece/battery-sentinel)** add-on. It uses its settings (per-device thresholds, battery type, last replacement, ignored or paused devices) and shows levels **live**. Tap a row to go straight to **the device page**.

> ✨ **Zero YAML.** Add the card from the card picker: it finds Sentinel on its own, and every setting is in the visual editor.

### At a glance

- 🚦 **Readable instantly**: red rows (replace), orange (watch), green (OK) and grey (unreachable device), sorted from most urgent to fullest.
- 📊 **Summary**: “47 batteries tracked — 6 to watch · 2 unreachable”.
- 🔋 **Sentinel info**: battery type (CR2032, AAA ×2…), each device's own alert threshold, last replacement date, paused devices 🔕, ignored devices hidden.
- 📡 **Unreachable**: devices that no longer respond are listed with how long ago.
- 👆 **Clickable**: a tap opens the device page, a long press its more-info dialog; both can be changed.
- 🎞️ **Animated**: cascading appearance, gauge filling under each row, pulsing red alert, expanding “Show the other batteries” list.
- ⚡ **Live**: levels updated in real time, Sentinel settings re-read every 5 minutes (↻ button to force).
- 🛟 **Always useful**: without Sentinel, the card shows Home Assistant's batteries.
- 🌍 **8 languages**: English, French, German, Spanish, Italian, Dutch, Portuguese and Polish.

| Overview | Expanded list |
|---|---|
| ![Overview](docs/images/apercu.png) | ![Expanded list](docs/images/deplie.png) |

*Screenshots in French — the card follows the language of your Home Assistant profile.*

### 🆕 What's new in 1.2.0

- 👆 **Tap and long-press actions** ([#1](https://github.com/kaaribou/holm-sentinel-card/issues/1)): each row can open **the device page**, **the entity's more-info dialog** or **nothing**. By default, a tap opens the device page (as before) and a long press the more-info dialog. **Actions** section of the editor, or `tap_action` / `hold_action` in YAML. See [Tap and long press](#tap-and-long-press).

### What's new in 1.1.0

- 🌍 **The card speaks 8 languages**: English, French, German, Spanish, Italian, Dutch, Portuguese and Polish, editor included. It follows the language of your Home Assistant profile (English if your language isn't translated yet); the `language` option lets you force one.

---

## Requirements

> [!IMPORTANT]
> To get the Sentinel info (thresholds, battery type, replacement, unreachable devices), you need:
> - **Home Assistant OS or Supervised** (add-ons require the Supervisor);
> - the **[Battery Sentinel Plus](https://github.com/smcneece/battery-sentinel)** add-on installed and **started**.
>
> Without Sentinel, the card still works with all Home Assistant “battery” entities, without this extra information.

The card reads Sentinel's data **through Home Assistant** (the add-on's built-in access): nothing to open on the network, no address or key to enter, and it works over HTTPS and from outside.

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
| 🔴 Red | level below the **red threshold** (Sentinel: 10% by default) |
| 🟠 Orange | level below the **orange threshold** (Sentinel: 25% by default) **or** below the alert threshold set for that device in Sentinel |
| ⚪ Grey | unreachable device (unavailable or unknown) |
| 🟢 Green | all good |

Thresholds follow Sentinel's colour settings; you can override them in the card.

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
| `show_type` | Battery type label | `true` |
| `show_bar` | Animated gauge under each row | `true` |
| `show_area` | Device room | `false` |
| `show_replaced` | Last replacement date | `false` |
| `show_unavailable` | Unreachable devices | `true` |
| `show_ok` | Healthy batteries | `true` |
| `hide_ignored` | Hide devices set to “Ignore” in Sentinel | `true` |
| `hide_browser` | Hide browser batteries (Browser Mod) | `true` |
| `red_threshold` / `yellow_threshold` | Custom thresholds (%) | Sentinel's |
| `exclude` | Entities never to show | — |
| `tap_action` | Tap action: `device`, `more-info`, `none` | `device` |
| `hold_action` | Long-press action: `device`, `more-info`, `none` | `more-info` |
| `addon` | Add-on ID if different | automatic detection |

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
| “Source: Home Assistant” instead of “Battery Sentinel” | The add-on isn't started or isn't installed. Start it, then tap ↻. |
| A device doesn't show | It may be hidden or set to “Ignore” in Sentinel, excluded in the card, or it's a browser battery (`hide_browser` option). |
| Tapping doesn't open the device page | The devices page is part of Home Assistant settings: it is reserved for administrator accounts. For other accounts, set `tap_action: more-info`. |
| Phones and tablets in the list | Add them to `exclude`, or set them to “Ignore” in Sentinel. |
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
