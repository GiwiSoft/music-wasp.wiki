# Troubleshooting

## No audio device

MusicWasp runs even when no audio device is available; the audio engine reports an error in the
window. Check that ALSA/PipeWire/PulseAudio is running and that the selected output device in
Settings exists.

On Linux, install ALSA development headers before building.

## Native Wayland drag-and-drop

Native Wayland is the default. File drops use winit's data-device support. Text clipboard uses the
same data device so compositors such as Hyprland deliver both.

If a compositor misbehaves, force XWayland for one launch:

```bash
MUSICWASP_X11=1 musicwasp
```

## Files no longer appear

Renames and deletions are not pruned automatically. Open main menu → **Library hygiene** to review
missing rows. Removing entries only touches the database; audio files stay on disk. Re-scan the
folder after restoring files.

## Duplicate tracks

Hygiene also groups tracks sharing normalized artist, title and album. Review before removing. Tracks
that are genuinely different recordings but share tags may be intentionally grouped.

## Scan appears stuck

Scans run in the background. Counts are live; unchanged files are skipped quickly, while first-time
tag reading can take longer. Stop after the current file with the X beside the spinner in
Settings → General.

## Reset settings

Delete `settings.json` from the data directory. To start with a completely fresh library, remove the
data directory. Audio files are never deleted by MusicWasp.

## Invalid skins.json

A malformed `skins.json` is ignored and the built-in skins remain available. Check the JSON syntax,
then restart. Colour values must be `#rrggbb` or `#rrggbbaa`.

## Translation missing

English is the fallback catalogue. Add the missing key to `assets/i18n/*.json` or use an English
fallback until it is translated.

## Get help

Open an issue with:

- platform and desktop/compositor
- MusicWasp version
- whether native Wayland or X11 was used
- the relevant error text
- `MUSICWASP_DATA_DIR` isolation details, if used
