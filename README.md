<div align="center">

# Mumen (無面)

A light porcelain-teal theme for [Omarchy](https://omarchy.org/) 4.6. A faceless android watches the morning mist over Taipei.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/mumen)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-0D9488?style=flat-square&labelColor=DAE8E7)](https://omarchy.org/)
[![Mode Light](https://img.shields.io/badge/Mode-Light-0B6E66?style=flat-square&labelColor=DAE8E7)](#color-palette)
[![Ghostty Theme](https://img.shields.io/badge/Ghostty-Theme-2B7325?style=flat-square&labelColor=DAE8E7)](#ghostty-theme)
[![Fastfetch Pixel Art](https://img.shields.io/badge/Fastfetch-Pixel%20Art-9C4708?style=flat-square&labelColor=DAE8E7)](#fastfetch-theme)
[![Intro Morning Mist](https://img.shields.io/badge/Intro-Morning%20Mist-2F5FAE?style=flat-square&labelColor=DAE8E7)](#intro)
[![License MIT](https://img.shields.io/badge/License-MIT-6127A2?style=flat-square&labelColor=DAE8E7)](LICENSE)

</div>

![Mumen desktop with Neovim, btop and Fastfetch beside the faceless observer](previews/desktop.jpg)

## The story of *Mumen no Kansokusha*

High above the Taipei basin, a rusted steel relay girder juts out from an abandoned service tower. A decommissioned reconnaissance android sits on the edge of the beam in a weathered sea-teal pilot jacket. Its smooth porcelain faceplate has no eyes and no mouth. It reflects only the pale morning sky.

Across the basin, Taipei 101 rises out of low seafoam mist while the city wakes below. Commuter trains start their early runs, and soft daylight spreads over wet concrete rooftops. Up on the steel truss, none of the city noise arrives. The android rests its hands on one knee and watches Taipei wake in total stillness.

That quiet vantage point is **無面の観測者 (*Mumen no Kansokusha*)**, the faceless observer over Taipei.

**Mumen** brings that clear, decluttered morning light to your desktop. Porcelain mist-teal surfaces (`#E8F2F1` and `#DAE8E7`) keep long work sessions calm. Deep slate-teal ink (`#132424`) holds crisp 14.10:1 AAA contrast, while canonical 0xWulf teal borders (`#14B8A6` to `#0D9488`) and soft sea-mist selections (`#BEDFD9`) mark focus.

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

The surfaces come from the porcelain sky and the haze around Taipei 101 in the wallpaper, paired with weathered sea-teal accents (`#0B6E66`, `#0D897F`, `#14B8A6`). Main text reaches 14.10:1 WCAG AAA contrast on `#E8F2F1`, and every normal ANSI color clears 5.14:1 on the canvas and 4.66:1 on the top bar.

Green leans toward camphor leaves, so you can tell it from the teal in a diff or a status line. Red is darker than green, which helps in simulated red-green color blindness. Red is for errors.

### Base, surfaces, borders, and accents

| Token | Role | Hex | OKLCH | Contrast on `#E8F2F1` |
|---|---|---|---|---|
| `background` | Primary surface (windows, terminal, menus) | `#E8F2F1` | `oklch(0.953 0.0107 189.8)` | 1.00:1 |
| `lighter_background` | Porcelain card and tooltip surface | `#F3FAF9` | `oklch(0.980 0.0075 186.9)` | 1.08:1 |
| `dark_background` | Secondary surface and frosted bar (`0.85` alpha) | `#DAE8E7` | `oklch(0.920 0.0150 191.7)` | 1.10:1 |
| `darker_background` | Recessed girder haze surface | `#C5DBD8` | `oklch(0.874 0.0239 186.9)` | 1.27:1 |
| `selection` | Soft sea-mist selection wash | `#BEDFD9` | `oklch(0.878 0.0357 183.3)` | 1.25:1 |
| `foreground` | Primary slate-teal ink | `#132424` | `oklch(0.245 0.0227 195.8)` | 14.10:1 |
| `light_foreground` | Deep sea-teal ink | `#1F4745` | `oklch(0.368 0.0452 191.0)` | 9.00:1 |
| `muted` | Muted labels and comments | `#3E5C5A` | `oklch(0.451 0.0356 190.7)` | 6.38:1 |
| `accent` / `cyan` | Weathered sea-teal accent | `#0B6E66` | `oklch(0.486 0.0826 185.9)` | 5.35:1 |
| `icon_mark` / `bright_cyan` | Active light-mode teal | `#0D897F` | `oklch(0.568 0.0974 185.7)` | 3.75:1 |
| `hyprland_active_border` | Active gradient (`teal-500` to `teal-600`) | `#14B8A6` to `#0D9488` | `oklch(0.704 0.1230 182.5)` to `oklch(0.600 0.1038 184.7)` | border |
| `hyprland_inactive_border` | Soft misty girder border | `#95B8B5` | `oklch(0.756 0.0380 190.0)` | border |

### Terminal ANSI 16 colors

| Slot | Name | Hex | OKLCH | Contrast on `#E8F2F1` |
|---|---|---|---|---|
| Black (`0`) | Slate-teal ink | `#132424` | `oklch(0.245 0.0227 195.8)` | 14.10:1 |
| Bright Black (`8`) | Muted slate teal | `#3E5C5A` | `oklch(0.451 0.0356 190.7)` | 6.38:1 |
| Red (`1`) | Cel crimson | `#931B45` | `oklch(0.440 0.1561 6.2)` | 7.41:1 |
| Bright Red (`9`) | Warm rose | `#B8325C` | `oklch(0.532 0.1719 6.5)` | 5.04:1 |
| Green (`2`) | Camphor green | `#2B7325` | `oklch(0.493 0.1334 142.0)` | 5.14:1 |
| Bright Green (`10`) | Bright camphor green | `#3B8A34` | `oklch(0.564 0.1447 142.0)` | 3.78:1 |
| Yellow (`3`) | Weathered ochre | `#6F4200` | `oklch(0.423 0.0934 67.2)` | 7.50:1 |
| Bright Yellow (`11`) | Girder amber | `#95610C` | `oklch(0.536 0.1112 71.6)` | 4.61:1 |
| Blue (`4`) | Overcast sky blue | `#2F5FAE` | `oklch(0.495 0.1366 259.9)` | 5.46:1 |
| Bright Blue (`12`) | Clear steel blue | `#4577C8` | `oklch(0.574 0.1366 259.6)` | 3.89:1 |
| Magenta (`5`) | Dusk violet | `#6127A2` | `oklch(0.427 0.1843 299.9)` | 7.93:1 |
| Bright Magenta (`13`) | Soft iris | `#7B49CC` | `oklch(0.532 0.1932 296.9)` | 5.02:1 |
| Cyan (`6`) | Deep sea teal | `#0B6E66` | `oklch(0.486 0.0826 185.9)` | 5.35:1 |
| Bright Cyan (`14`) | Active sea teal | `#0D897F` | `oklch(0.568 0.0974 185.7)` | 3.75:1 |
| White (`7`) | Frosted mist bar | `#DAE8E7` | `oklch(0.920 0.0150 191.7)` | 1.10:1 |
| Bright White (`15`) | Porcelain highlight | `#F3FAF9` | `oklch(0.980 0.0075 186.9)` | 1.08:1 |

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
