# 🌌 Velvet Dusk

An atmospheric dark theme for **Omarchy 4** featuring deep obsidian-plum velvet surfaces, orchid-lavender to dusty-rose gradient borders, crisp high-contrast twilight typography, and matching silent intros and seamless loops for every wallpaper.

![Preview](preview.png)

## ✨ Features

- **Signature Obsidian-Plum Palette**: Rich twilight base (`#191523` / `#13101B` / `#0D0B14`) with orchid-lavender (`#C9A0F7`), dusty-rose (`#D48EB6` / `#EB7F9E`), sage-mint, dusk-peach, and horizon-cyan accents.
- **Window Borders**: 90° gradient transitioning from **Orchid Lavender** (`rgba(C9A0F7ff)`) to **Dusty Rose** (`rgba(D48EB6ff)`).
- **Wallpapers**: 6 curated dusk wallpapers in crisp WebP (including 4 original surreal Velvet Dusk scenes) for fast installs and sharp playback.
- **Intros & Seamless Loops**: Every wallpaper ships with a matching silent H.264 one-shot intro and seamless ambient loop for Omarchy's wallpaper engine (OWE).
- **Complete Omarchy 4 Integration**: Ships `colors.toml` (with `splash_*` and `icon_*` gradient tokens), `shell.toml`, `shell.lock.toml`, `btop.theme`, `chromium.theme`, `keyboard.rgb`, `icons.theme`, matching `unlock.png` / `preview-unlock.png`, and `vencord.theme.css` — with zero ignored legacy config files.

## 🎬 Wallpapers, Intros & Loops

| Wallpaper | Intro (`backgrounds/intros/`) | Loop (`backgrounds/loops/`) |
| :--- | :--- | :--- |
| `1-midnight-nebula.webp` | Visor slit laser ignition, anamorphic flare, and rim-light reveal (5.0 s, 30 fps) | Breathing visor halo, dual-tone rim light, and diagonal ember sparks (10.0 s, 24 fps) |
| `2-velvet-portrait.webp` | Smooth velvet-plum bloom with bokeh orbs and sakura-lavender petals (4.8 s, 30 fps) | Seamless lavender/rose petals, side-margin bokeh, and soft backlight (10.0 s, 24 fps) |
| `3-velvet-archway.webp` | Gothic obsidian archway emerging through billowing lavender-rose mist (4.8 s, 30 fps) | Volumetric portal mist, moonlit cloud rim, and mirror-lake shimmer (10.0 s, 24 fps) |
| `4-wisteria-nocturne.webp` | Twilight wisteria canopy reveal with falling glowing petals (4.8 s, 30 fps) | Drifting orchid-lavender petals, canopy backlight, and water mist (10.0 s, 24 fps) |
| `5-obsidian-monolith.webp` | Hovering monolith ring awakening with cascading aurora curtains (4.8 s, 30 fps) | Shimmering lavender/rose/cyan aurora streams and drifting valley fog (10.0 s, 24 fps) |
| `6-crescent-sea.webp` | Submerged stone crescent rising from misty dusty-rose twilight (4.8 s, 30 fps) | Rolling sea mist, afterglow horizon breath, and moonlight water glints (10.0 s, 24 fps) |

Toggle intros on or off in Omarchy with:

```bash
omarchy theme bg intro toggle
```

## 🔒 Unlock Screen

![Unlock Preview](preview-unlock.png)

## 🎨 Palette

| Role | Color | Hex |
| :--- | :--- | :--- |
| **Background** | Obsidian Plum | `#191523` |
| **Dark Background** | Midnight Mantle | `#13101B` |
| **Darker Background** | Deep Velvet Void | `#0D0B14` |
| **Surface** | Velvet Slate Card | `#292338` |
| **Selection** | Plum Charcoal | `#3B3150` |
| **Foreground** | Lavender Ivory | `#E4DDF5` |
| **Muted Text** | Dusk Slate | `#6E6385` |
| **Accent** | Orchid Lavender | `#C9A0F7` |
| **Active Border** | Lavender → Dusty Rose (90°) | `rgba(C9A0F7ff)` → `rgba(D48EB6ff)` |
| **Inactive Border** | Velvet Outline | `rgba(292338aa)` |

### ANSI Colors

- **Normal**: `Black #292338` | `Red #EB7F9E` | `Green #98DCBA` | `Yellow #F2BC94` | `Blue #8FB3F7` | `Magenta #C9A0F7` | `Cyan #87D3E6` | `White #E4DDF5`
- **Bright**: `Black #54486B` | `Red #F79EB8` | `Green #B3ECD0` | `Yellow #FAD2B4` | `Blue #ADC9FF` | `Magenta #DFC2FF` | `Cyan #A8E3F2` | `White #FAF7FF`

## 🚀 Installation

### Using Omarchy

```bash
omarchy theme install https://github.com/m7sh/velvet-dusk-theme.git
omarchy theme set "Velvet Dusk"
```

### Manual Installation

```bash
git clone https://github.com/m7sh/velvet-dusk-theme.git ~/.config/omarchy/themes/velvet-dusk
omarchy theme set "Velvet Dusk"
```
