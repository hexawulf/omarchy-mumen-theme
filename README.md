# mumen: 無面 (*Mumen no Kansokusha*)

> "The Faceless Observer." A light desktop theme for [Omarchy](https://omarchy.org/) built on the canonical 0xWulf teal palette above a misty Taipei morning.

![mumen live desktop](previews/desktop.jpg)

## The story of *Mumen no Kansokusha*

High above the Taipei basin, a rusted steel relay girder juts out from an abandoned service tower. A decommissioned reconnaissance android sits on the edge of the beam in a weathered sea-teal pilot jacket. Its smooth porcelain faceplate has no eyes and no mouth. It reflects only the pale morning sky.

Across the basin, Taipei 101 rises out of low seafoam mist while the city wakes below. Commuter trains start their early runs, and soft daylight spreads over wet concrete rooftops. Up on the steel truss, none of the city noise arrives. The android rests its hands on one knee and watches Taipei wake in total stillness.

That quiet vantage point is **無面の観測者 (*Mumen no Kansokusha*)**, the faceless observer over Taipei.

**mumen** brings that clear, decluttered morning light to your desktop. Porcelain mist-teal surfaces (`#F0F8F7` and `#E2F2F0`) keep long work sessions calm. Sharp manga-ink text (`#0B1313`) holds crisp contrast, while canonical 0xWulf teal borders (`#14B8A6` to `#0D9488`) and mint selections (`#99F6E4`) mark focus.

---

## Previews

| Live desktop (Hyprland, Omarchy Shell, Ghostty) | Concept banner (`無面の観測者`) | Palette and contrast preview (`omarchy agent look`) |
|---|---|---|
| ![mumen live desktop](previews/desktop.jpg) | ![mumen concept banner](previews/concept.jpg) | ![mumen palette preview](previews/palette.png) |

### Boot and theme-switch intro

Omarchy 4.5 and newer play [`backgrounds/intros/1-mumen.mp4`](backgrounds/intros/1-mumen.mp4) automatically at login or when you switch to **mumen**. Morning haze drifts across the Taipei basin and clears onto Taipei 101 and the static wallpaper. Select the preview below for the full 2560x1440 video.

[![mumen Taipei morning intro preview](previews/intro-mumen.webp)](backgrounds/intros/1-mumen.mp4)

---

## Installation and activation

### 1. Install and activate the theme

```bash
omarchy theme install https://github.com/hexawulf/omarchy-mumen-theme.git
omarchy theme set mumen
```

You can also install from the Omarchy menu. Open **Install > Style > Theme**, paste the repository URL, and choose **Mumen** under **Style > Theme** (`Super + Ctrl + Shift + Space`).

### 2. Optional Hyprland window metrics

For security, `omarchy theme install` ignores `.lua` files from cloned repositories. Omarchy still applies active and inactive window border colors (`#14B8A6` to `#0D9488`, inactive `#95B8B5`) directly from `colors.toml`. To add `10px` rounded corners, airy gaps, and soft light-mode shadows, put this block in `~/.config/hypr/looknfeel.lua`:

```lua
hl.config({
  general = {
    gaps_in = 6,
    gaps_out = 12,
  },
  decoration = {
    rounding = 10,
    shadow = {
      enabled = true,
      range = 20,
      render_power = 3,
      color = "rgba(11191926)",
      color_inactive = "rgba(11191914)",
    },
  },
})
```

Then reload Hyprland:

```bash
hyprctl reload && hyprctl configerrors
```

### 3. Special Ghostty light theme (`Mumen`)

[`extras/ghostty/Mumen`](extras/ghostty/Mumen) is a standalone porcelain-teal light theme for Ghostty. It lives under `extras/ghostty/` so `omarchy theme install` keeps it cleanly with no root terminal-config warnings.

Install it from your local Omarchy theme folder:

```bash
mkdir -p ~/.config/ghostty/themes
cp ~/.config/omarchy/themes/mumen/extras/ghostty/Mumen ~/.config/ghostty/themes/Mumen
```

Then select it in `~/.config/ghostty/config`:

```ini
theme = Mumen
```

If your `~/.config/ghostty/config` loads Omarchy dynamic terminal theming, comment out the `config-file = ?"~/.local/state/omarchy/current/theme/ghostty.conf"` line or map `mumen` inside an Omarchy `theme-set` hook. Reload open Ghostty windows with `omarchy-restart-terminal`.

### 4. Optional Fastfetch theme

[`extras/fastfetch/`](extras/fastfetch) holds a [Fastfetch](https://github.com/fastfetch-cli/fastfetch) layout with true-color pixel art. It shows the faceless observer on the girder and Taipei 101 in the mist. The text colors come from the Ghostty theme in this repository.

![Mumen Fastfetch theme in Ghostty](previews/fastfetch.png)

An install from the Omarchy Marketplace can leave out the `extras/` folder, so clone the repository first:

```bash
git clone https://github.com/hexawulf/omarchy-mumen-theme.git
mkdir -p ~/.config/fastfetch/themes/mumen
cp omarchy-mumen-theme/extras/fastfetch/{config.jsonc,logo.txt} ~/.config/fastfetch/themes/mumen/
```

Show it once without changing your setup:

```bash
fastfetch -c ~/.config/fastfetch/themes/mumen/config.jsonc
```

To make it the default, save a copy of your current config and link the new one:

```bash
[ -e ~/.config/fastfetch/config.jsonc ] && mv ~/.config/fastfetch/config.jsonc ~/.config/fastfetch/config.jsonc.bak
ln -s ~/.config/fastfetch/themes/mumen/config.jsonc ~/.config/fastfetch/config.jsonc
```

If you already use the Fastfetch hook from [Frost Echo](https://github.com/hexawulf/omarchy-frost-echo), skip the last step. The hook finds these files and switches to them when you select the theme.

---

## Canonical 0xWulf teal palette (light mode)

Every surface, ink, and accent pairs the canonical 0xWulf teal standard (`#14B8A6`, `#0D9488`, `#0F766E`, `#99F6E4`, `#134E4A`) with the porcelain-white sky and Taipei 101 haze of `backgrounds/1-mumen.jpg`. Primary text (`#0B1313`) reaches 17.44:1 WCAG contrast on `#F0F8F7`, muted text (`#3E6361`) reaches 6.16:1, and every normal ANSI ink (slots `0` through `7`) clears WCAG AA (4.5:1).

### Base, surfaces, borders, and accents

| Token | Role | Hex | OKLCH | Contrast on `#F0F8F7` |
|---|---|---|---|---|
| `background` | Primary surface (windows, terminal, menus) | `#F0F8F7` | `oklch(0.973 0.0086 188.1)` | 1.00:1 |
| `lighter_background` | Porcelain card and tooltip surface | `#F7FCFB` | `oklch(0.987 0.0054 183.0)` | 1.04:1 |
| `dark_background` | Secondary surface and frosted bar (`0.85` alpha) | `#E2F2F0` | `oklch(0.949 0.0171 187.9)` | 1.07:1 |
| `darker_background` | Recessed girder haze surface | `#CDE7E4` | `oklch(0.908 0.0277 188.3)` | 1.21:1 |
| `selection` | Canonical light-UI selection (`teal-200`) | `#99F6E4` | `oklch(0.910 0.0927 180.4)` | 1.17:1 |
| `foreground` | Primary manga ink | `#0B1313` | `oklch(0.179 0.0121 196.1)` | 17.44:1 |
| `light_foreground` | Deep teal ink (`teal-900`) | `#134E4A` | `oklch(0.386 0.0590 188.4)` | 8.79:1 |
| `muted` | Muted labels and comments | `#3E6361` | `oklch(0.471 0.0425 191.5)` | 6.16:1 |
| `accent` / `cyan` | Light-mode primary teal (`teal-700`) | `#0F766E` | `oklch(0.511 0.0861 186.4)` | 5.08:1 |
| `icon_mark` / `bright_cyan` | Canonical brand teal (`teal-600`) | `#0D9488` | `oklch(0.600 0.1038 184.7)` | 3.47:1 |
| `hyprland_active_border` | Active gradient (`teal-500` to `teal-600`) | `#14B8A6` to `#0D9488` | `oklch(0.704 0.1230 182.5)` to `oklch(0.600 0.1038 184.7)` | border |
| `hyprland_inactive_border` | Soft misty girder border | `#95B8B5` | `oklch(0.749 0.0295 190.4)` | border |

### Terminal ANSI 16 colors

| Slot | Name | Hex | OKLCH | Contrast on `#F0F8F7` |
|---|---|---|---|---|
| Black (`0`) | Manga ink | `#0B1313` | `oklch(0.179 0.0121 196.1)` | 17.44:1 |
| Bright Black (`8`) | Deep teal ink (`teal-900`) | `#134E4A` | `oklch(0.386 0.0590 188.4)` | 8.79:1 |
| Red (`1`) | Cel crimson | `#BE3A52` | `oklch(0.548 0.1677 14.2)` | 4.97:1 |
| Bright Red (`9`) | Warm rose | `#D44B64` | `oklch(0.606 0.1722 13.0)` | 3.90:1 |
| Green (`2`) | Basin emerald | `#177A5E` | `oklch(0.518 0.0976 168.5)` | 4.89:1 |
| Bright Green (`10`) | Bright jade | `#138F6E` | `oklch(0.580 0.1125 168.6)` | 3.76:1 |
| Yellow (`3`) | Weathered ochre | `#9A6208` | `oklch(0.545 0.1154 70.0)` | 4.72:1 |
| Bright Yellow (`11`) | Girder amber | `#B8740E` | `oklch(0.617 0.1315 68.4)` | 3.51:1 |
| Blue (`4`) | Overcast sky blue | `#1D609E` | `oklch(0.480 0.1195 250.6)` | 6.05:1 |
| Bright Blue (`12`) | Clear steel blue | `#2574BD` | `oklch(0.549 0.1362 250.5)` | 4.52:1 |
| Magenta (`5`) | Dusk violet | `#6E3BC4` | `oklch(0.493 0.2004 295.0)` | 6.31:1 |
| Bright Magenta (`13`) | Soft iris | `#8552DB` | `oklch(0.566 0.1999 296.6)` | 4.61:1 |
| Cyan (`6`) | Canonical deep teal (`teal-700`) | `#0F766E` | `oklch(0.511 0.0861 186.4)` | 5.08:1 |
| Bright Cyan (`14`) | Canonical active teal (`teal-600`) | `#0D9488` | `oklch(0.600 0.1038 184.7)` | 3.47:1 |
| White (`7`) | Slate mist | `#3E6361` | `oklch(0.471 0.0425 191.5)` | 6.16:1 |
| Bright White (`15`) | Pale slate mist | `#5E8280` | `oklch(0.578 0.0361 191.5)` | 3.87:1 |

---

## What this theme ships

This repository targets Omarchy 4.x and keeps executable files out of the root directory so `omarchy theme install` runs with no warnings.

- `colors.toml`: Complete canonical teal light palette (`mode = "light"`). Omarchy templates generate configs for Hyprland borders, foot, Ghostty, Alacritty, Kitty, Neovim, Helix, VS Code, Obsidian, Qt, GTK, Chromium, and Claude/Pi.
- `shell.toml`: Omarchy Shell surface overrides for the frosted `#E2F2F0` top bar (`0.85` alpha), `#14B8A6` notification borders, `#0D9488` focus rings, and `#99F6E4` launcher selections.
- `btop.theme`: Light porcelain-teal system monitor palette for CPU, memory, network, and disk graphs.
- `chromium.theme`: Browser frame color that matches the top bar.
- `extras/ghostty/Mumen`: Standalone porcelain-teal light theme for Ghostty.
- `extras/fastfetch/`: Fastfetch layout (`config.jsonc`) and pixel art (`logo.txt`) that match the Ghostty theme.
- `light.mode`: Light-mode marker file for older Omarchy versions.
- `backgrounds/1-mumen.jpg`: Clean 2720x1530 wallpaper with the faceless observer and Taipei 101.
- `backgrounds/intros/1-mumen.mp4`: 5.2-second Taipei morning mist boot and theme-switch intro (2560x1440, 24 fps, H.264).
- `preview.png` and `previews/`: Live desktop (`1920x1080` preview), palette preview, concept artwork banner (`無面の観測者`), and looping WebP intro preview.

---

## Author and license

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`).  
Licensed under the [MIT License](LICENSE).
