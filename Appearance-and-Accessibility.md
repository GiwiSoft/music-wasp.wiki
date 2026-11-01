# Appearance and Accessibility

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
- Winamp Classic
- High contrast
- Liquid Glass Dark
- Liquid Glass White
- MusicWasp Light

Select a skin in Settings. The choice, toolbar logo and window icon are remembered.

High contrast uses a black background, white text and a bright yellow accent. Liquid Glass uses a
gradient backdrop with translucent panels, rounded surfaces and layered shadows.

## Custom skins

Built-in definitions live in `assets/skins.json`. To add or override skins, place a `skins.json`
beside `settings.json` in the data directory.

```json
{
  "skins": [
    {
      "id": "berry",
      "label": "Berry",
      "aliases": ["berry-pink"],
      "icon": "berry.png",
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
`skins.json`. Missing palette fields fall back to MusicWasp Dark. `glass: true` enables the
translucent backdrop; optional `backdrop` supplies four corner colours. `square` and `compact`
support classic skins such as Winamp Classic.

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
| Edit tags | `Ctrl+F2` |
| Focus search box | `Ctrl+F` |
| Open settings | `Ctrl+,` |
| Open equalizer | `Ctrl+E` |

Bindings are rebindable in Settings → Keybindings. Conflicts are highlighted.
