# 🌌 Velvet Dusk

An aesthetic, modern dark theme featuring deep velvet slate surfaces, soft pastel lavender to dusty rose gradient borders, zero-rounding sharp window styling, and high-contrast pastel typography.

![Preview](preview.png)

## ✨ Features

- **Window Borders**: Elegant 90° gradient transitioning from soft **Pastel Lavender** (`rgba(BFA7DBff)`) to **Dusty Rose Pink** (`rgba(C18FB1ff)`).
- **Sharp Modern Look**: Zero-rounding borders (`rounding = 0`) for a crisp, clean tiling window aesthetic.
- **Deep Velvet Slate**: `#1E1E2E` base with `0.90` opacity and blur across terminals and popups.
- **Comfortable Typography**: Luminous lavender-white (`#CDD6F4`) for maximum readability and zero eye fatigue.
- **Curated Wallpapers**: 3 high-resolution anime backgrounds included in `backgrounds/`.
- **Theme Intros & Loops**: Matching silent H.264 intro clips (`backgrounds/intros/`) and seamless ambient loops (`backgrounds/loops/`) for all 3 wallpapers.
- **Discord / Vesktop Theme**: Complete Vencord theme matching Velvet Dusk with soft lavender and dusty rose accents.

## 🎨 Palette

| Role | Color | Hex |
| :--- | :--- | :--- |
| **Background** | Deep Velvet Slate | `#1E1E2E` |
| **Dark Background** | Midnight Mantle | `#181825` |
| **Surface** | Dark Slate Card | `#313244` |
| **Foreground** | Lavender White | `#CDD6F4` |
| **Muted Text** | Twilight Slate | `#6C7086` |
| **Selection** | Slate Charcoal | `#45475A` |
| **Active Border** | Lavender ➔ Rose Pink (90°) | `rgba(BFA7DBff)` ➔ `rgba(C18FB1ff)` |
| **Inactive Border** | Slate Outline | `rgba(313244aa)` |

### ANSI Colors

- **Normal**: `Black #313244` | `Red #F38BA8` | `Green #A6E3A1` | `Yellow #FAB387` | `Blue #89B4FA` | `Magenta #CBA6F7` | `Cyan #89DCEB` | `White #CDD6F4`
- **Bright**: `Black #585B70` | `Red #FF8EAB` | `Green #B7F0B2` | `Yellow #FBE8BA` | `Blue #A6C8FF` | `Magenta #DFB8FF` | `Cyan #A6EDFB` | `White #FFFFFF`

## 🎬 Intros & Loops

Each wallpaper in `backgrounds/` includes a matching one-shot intro and seamless ambient loop for Omarchy's wallpaper engine:

| Wallpaper | Intro (`backgrounds/intros/`) | Loop (`backgrounds/loops/`) |
| :--- | :--- | :--- |
| `1-anime-frame.png` | Kinetic 6-panel alternating split reveal with glowing dividers (5.0 s, 30 fps) | Per-panel elemental ambient glow and rising motes (8.0 s, 24 fps) |
| `2-alini.png` | Velvet halo bloom with bokeh orbs and drifting lavender petals (4.8 s, 30 fps) | Seamless sakura-lavender petals, side-margin bokeh, and soft backlight (10.0 s, 24 fps) |
| `3-midnight-nebula.jpg` | Visor slit laser ignition, anamorphic flare, and rim-light reveal (5.0 s, 30 fps) | Breathing visor halo, dual-tone rim light, and diagonal ember sparks (10.0 s, 24 fps) |

You can toggle intros on or off in Omarchy with:

```bash
omarchy theme bg intro toggle
```

## 🚀 Installation

### Using Omarchy

```bash
omarchy theme install https://github.com/m7sh/velvet-dusk-theme.git
omarchy theme set "Velvet Dusk"
```

### Manual Installation

Clone into your Omarchy themes folder:

```bash
git clone https://github.com/m7sh/velvet-dusk-theme.git ~/.config/omarchy/themes/velvet-dusk
omarchy theme set "Velvet Dusk"
```
