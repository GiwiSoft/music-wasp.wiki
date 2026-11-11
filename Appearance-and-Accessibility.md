# Appearance and Accessibility

![Settings and appearance](https://raw.githubusercontent.com/GiwiSoft/music-wasp/main/docs/settings.png)

## Languages

Bundled UI languages:

- English (default)
- French
- German
- Spanish

Change the language live in **Settings → General**. Translation keys live in `assets/i18n/`; English
is the complete fallback catalogue. Missing keys fall back to English.

## Built-in skins

- MusicWasp Dark
- Midnight
- Forest
- Mono
- Material Dark
- Material Light
- Cosmic Dark
- Cosmic Light
- Cupertino Dark
- Cupertino Light
- Winamp Classic
- High contrast
- Liquid Glass Dark
- Liquid Glass White
- MusicWasp Light

Select a skin in Settings. The choice, toolbar logo and window icon are remembered.

High contrast uses a black background, white text and a bright yellow accent. Liquid Glass uses a
gradient backdrop with translucent panels, rounded surfaces and layered shadows.

## Visual design

The UI ships with the [Inter](https://rsms.me/inter/) typeface (Regular and SemiBold, embedded in the
binary under the SIL Open Font License). Skins change colours and surface treatment; the shared
layout and type scale keep every skin usable.

- rounded panels and controls, with soft shadows on roomier skins
- accent bar and accent text on the selected browser row and track row
- hover transitions, overlay scrollbars on roomier skins and a pointing-hand cursor on interactive
  controls
- semibold track titles, album titles and section headers
- `square` skins (for example Winamp Classic) keep sharp corners and flat surfaces
- `compact` skins tighten spacing and control heights, including the larger-text mode

Panels, buttons and table rows all follow the active palette. Light and dark skins rebuild the full
egui `Visuals`, so dialogs, menus, sliders and text fields match the selected skin automatically.

## Editing skins

The SKIN section in **Settings → Look and feel** has four actions:

- **Open skins folder** - reveals the data directory that holds `skins.json`
- **Reload skins** - re-reads `skins.json` after an external edit and re-applies the selection
- **Duplicate selected skin** - writes a `<id>-copy` entry with the current colours and switches to it
- **Edit colours…** - opens the palette editor

The palette editor previews every colour change immediately. **Save to skins.json** stores the
palette as an entry with the same id, so editing a built-in skin creates a user override; **Reset**
restores the stored palette and **Cancel** leaves without saving.

Duplicated skins and saved palettes are normal `skins.json` entries and can be edited by hand or
removed by deleting the file or the entry and pressing **Reload skins**.

## Custom skins

Built-in definitions live in `assets/skins.json`. To add or override skins, place a `skins.json`
beside `settings.json` in the data directory. The skin editor writes to that file.

```json
{
  "skins": [
    {
      "id": "berry",
      "label": "Berry",
      "aliases": ["berry-pink"],
      "icon": "berry.png",
      "background": "backgrounds/berry.png",
      "background_gradient": ["#fbeef4", "#e8e4ff"],
      "background_angle": 135,
      "light": true,
      "glass": false,
      "palette": {
        "bg_dark": "#fbeef4",
        "bg_panel": "#fff7fa",
        "bg_row_alt": "#f8e4ed",
        "bg_selected": "#ffd6e7",
        "accent": "#d4145a",
        "text_dim": "#7a5262",
        "text": "#2a111b",
        "extreme_bg": "#f2dce6",
        "widget_inactive": "#f4dbe6",
        "widget_weak": "#f9ecf1",
        "widget_hover": "#efd1df"
      }
    }
  ]
}
```

Colours accept `#rrggbb` or `#rrggbbaa`. `icon` accepts `light`, `dark` or a path relative to
`skins.json`. `background` is an optional image path relative to `skins.json`; it is scaled to cover
the window and panels become slightly translucent so the image remains visible.
Images are JPEG, PNG or BMP. A file wider or taller than 8192 pixels, or one that would need more
than 512 MiB to decode, is ignored and the built-in look is used instead.

`background_gradient` accepts two or more colours and paints a linear background gradient.
`background_angle` is the direction in degrees (`0` = left to right, `90` = top to bottom, default
`135`). If both a gradient and an image are set, the image is drawn over the gradient. A gradient
replaces the glass backdrop and also makes panels slightly translucent. The built-in Cosmic skins use
this. Missing palette fields fall back to MusicWasp Dark. `glass: true` enables the
translucent backdrop; optional `backdrop` supplies four corner colours. `square` and `compact`
support classic skins such as Winamp Classic.

`bg_selected` drives selected rows, selected tabs and the text-selection colour. On opaque skins it is
blended slightly toward `bg_dark` so the fill stays soft; translucent and high-contrast skins use the
colour unchanged. Selection bars, hover washes and dividers are derived from the palette, so a custom
skin rarely needs more than the eleven palette entries.

## MilkDrop visualizer

The visualizer uses the pure-Rust [lactea](https://github.com/M0Rf30/lactea) MilkDrop 2/3 engine on
the app's `wgpu` device. The GUI renders with `wgpu` (Vulkan on Linux, DX12 on Windows, OpenGL ES
fallback), and post-EQ PCM from the playback thread feeds the preset analysis.

- **Settings → Visualizer** or the main menu toggles the feature
- 26 bundled presets: lactea originals and the classic Ryan Geiss pack; extra
  `.milk` / `.milk2` files go into
  `<data directory>/presets`
- **Selected preset** keeps one preset; **Shuffle all presets** switches every 10-180 seconds
- 30 or 60 fps target
- shown as a panel above the transport bar and as the background of the Now Playing screen
- **F11** toggles fullscreen; **Esc** leaves it
- the visualizer pauses rendering when disabled and does not touch the audio output

Preset rendering is deterministic for a given preset, audio stream and seed. Rendering is capped at
1280×720 internally and scaled to the panel, so 4K and HiDPI screens stay responsive.

## Track columns and layouts

Main menu → **Track columns**:

- reorder columns
- show or hide columns
- reset order, visibility and widths
- choose Standard, Compact or Album art

Drag column dividers in the table to resize. The configuration persists in `settings.json`.

## Accessibility

- logical Tab and Shift+Tab order
- icon-only controls expose tooltip text to screen readers
- text fields have associated labels
- album tiles and queue rows have descriptive AccessKit labels
- visible focus rings, stronger in high contrast
- larger text and controls mode at 120% scale
- high-contrast skin

## Keyboard shortcuts

| Action | Keys |
| :-- | :-- |
| Play / pause | `Space` |
| Play selected track | `Enter` |
| Next / previous track | `Ctrl+Right` / `Ctrl+Left` |
| Forward / backward 5 seconds | `Ctrl+Shift+Right` / `Ctrl+Shift+Left` |
| Stop | `Ctrl+.` |
| Volume up / down | `Ctrl+Up` / `Ctrl+Down` |
| Rename focused field / playlist | `F2` |
| Edit properties | `Ctrl+F2` |
| Focus search box | `Ctrl+F` |
| Open settings | `Ctrl+,` |
| Open equalizer | `Ctrl+E` |

Bindings are rebindable in Settings → Keybindings. Conflicts are highlighted.
