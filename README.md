<div align="center">

# Mumen (無面)

A light porcelain-teal theme for [Omarchy](https://omarchy.org/) 4.6. A faceless android watches the morning mist over Taipei.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/mumen)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-0D9488?style=flat-square&labelColor=E2F2F0)](https://omarchy.org/)
[![Mode Light](https://img.shields.io/badge/Mode-Light-0F766E?style=flat-square&labelColor=E2F2F0)](#color-palette)
[![Ghostty Theme](https://img.shields.io/badge/Ghostty-Theme-2D7B3E?style=flat-square&labelColor=E2F2F0)](#ghostty-theme)
[![Fastfetch Pixel Art](https://img.shields.io/badge/Fastfetch-Pixel%20Art-B45309?style=flat-square&labelColor=E2F2F0)](#fastfetch-theme)
[![Intro Morning Mist](https://img.shields.io/badge/Intro-Morning%20Mist-1D609E?style=flat-square&labelColor=E2F2F0)](#intro)
[![License MIT](https://img.shields.io/badge/License-MIT-6E3BC4?style=flat-square&labelColor=E2F2F0)](LICENSE)

</div>

![Mumen desktop with Neovim, btop and Fastfetch beside the faceless observer](previews/desktop.jpg)

## The story of *Mumen no Kansokusha*

High above the Taipei basin, a rusted steel relay girder juts out from an abandoned service tower. A decommissioned reconnaissance android sits on the edge of the beam in a weathered sea-teal pilot jacket. Its smooth porcelain faceplate has no eyes and no mouth. It reflects only the pale morning sky.

Across the basin, Taipei 101 rises out of low seafoam mist while the city wakes below. Commuter trains start their early runs, and soft daylight spreads over wet concrete rooftops. Up on the steel truss, none of the city noise arrives. The android rests its hands on one knee and watches Taipei wake in total stillness.

That quiet vantage point is **無面の観測者 (*Mumen no Kansokusha*)**, the faceless observer over Taipei.

**Mumen** brings that clear, decluttered morning light to your desktop. Porcelain mist-teal surfaces (`#F0F8F7` and `#E2F2F0`) keep long work sessions calm. Sharp manga-ink text (`#0B1313`) holds crisp contrast, while canonical 0xWulf teal borders (`#14B8A6` to `#0D9488`) and mint selections (`#99F6E4`) mark focus.

## Gallery

| Neovim, ANSI colors and btop | Omarchy menu and notification |
|---|---|
| ![Tiled Neovim, ANSI color test and btop](previews/tiled.jpg) | ![Omarchy menu and a notification](previews/menu.jpg) |

![Mumen title artwork](previews/concept.jpg)

### Intro

[![Mumen Taipei morning intro preview](previews/intro-mumen.webp)](backgrounds/intros/1-mumen.mp4)

### Palette

![Palette preview](previews/palette.png)

## Color palette

The teals are the canonical 0xWulf colors: `#14B8A6`, `#0D9488`, `#0F766E`, `#99F6E4` and `#134E4A`. The surfaces come from the porcelain sky and the haze around Taipei 101 in the wallpaper. Main text reaches 17.44:1 contrast on the background. Every normal ANSI color passes the WCAG AA limit of 4.5:1.

Green leans toward camphor leaves, so you can tell it from the teal in a diff or a status line. Red is for errors.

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
| Green (`2`) | Camphor green | `#2D7B3E` | `oklch(0.519 0.1209 147.9)` | 4.85:1 |
| Bright Green (`10`) | Bright camphor green | `#37914B` | `oklch(0.585 0.1351 148.1)` | 3.66:1 |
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

## Installation

### Omarchy

```bash
omarchy theme install https://github.com/hexawulf/omarchy-mumen-theme
omarchy theme set mumen
```

You can also open the Omarchy menu, go to **Install > Style > Theme** and paste the repository address.

The Ghostty file below needs this full install from GitHub. An install from the Omarchy Marketplace contains only the core theme files, which include the intro.

### Ghostty theme

Omarchy already colors Ghostty from this theme. Use this file on a system without Omarchy, or to keep these colors with another theme.

```bash
mkdir -p ~/.config/ghostty/themes
cp ~/.config/omarchy/themes/mumen/extras/ghostty/Mumen ~/.config/ghostty/themes/Mumen
```

Then add this line to `~/.config/ghostty/config`:

```ini
theme = Mumen
```

### Fastfetch theme

![Fastfetch with the pixel-art observer and Taipei 101](previews/fastfetch.png)

The [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras) repository has an installer. It adds this layout and an Omarchy hook. Fastfetch then uses the layout while the theme is active and returns to your own layout with other themes. It keeps a copy of your current config as `default.jsonc`.

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
./fastfetch-theme.sh install mumen --dry-run
./fastfetch-theme.sh install mumen
```

Run `./fastfetch-theme.sh uninstall mumen` to remove it. The layout needs a Nerd Font and a terminal with true color. This also works if you installed the theme from the Omarchy Marketplace.

#### Compact layout for small screens

The compact layout needs only 61 columns and 18 rows. It fits half of a 1366x768 laptop screen.

![Mumen compact Fastfetch layout](previews/fastfetch-compact.png)

```bash
./fastfetch-theme.sh install mumen --compact
```

To go back to the full layout, run the same command without `--compact`.

### Intro video

The theme includes the intro video. Morning haze drifts across the Taipei basin and clears onto Taipei 101. The last frame matches the wallpaper. Omarchy plays it at login and when you select the theme.

To turn all Omarchy intros off, run `omarchy theme bg intro disable`.

### Optional window style

Omarchy takes the window border colors from this theme. It does not install Lua files from a theme, so rounded corners, gaps and shadows are up to you. For the airy look, add this block to `~/.config/hypr/looknfeel.lua`:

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

## Files

- `colors.toml`: the full palette. Omarchy creates the app colors from it.
- `shell.toml`: bar, menu, launcher, notification and lock screen colors.
- `btop.theme`: btop colors that go from teal through ochre to crimson.
- `chromium.theme`: the browser frame color.
- `light.mode`: marks the theme as light for older Omarchy versions.
- `backgrounds/1-mumen.jpg`: the 2720x1530 wallpaper.
- `backgrounds/intros/1-mumen.mp4`: the 5-second morning mist intro (2560x1440, 24 fps).
- `extras/ghostty/Mumen`: the standalone Ghostty theme.
- `extras/fastfetch/`: the pixel-art logo and the layout, in full and compact size.

## License

Created by **Erling Wulf Weinreich (0xWulf)**, `dev@0xwulf.dev`.
Licensed under the [MIT License](LICENSE).
