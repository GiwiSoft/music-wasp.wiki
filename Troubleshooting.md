# Troubleshooting

## No audio device

MusicWasp runs even when no audio device is available; the audio engine reports an error in the
window. Check that ALSA/PipeWire/PulseAudio is running and that the selected output device in
Settings exists.

On Linux, install ALSA development headers before building.

## Native Wayland drag-and-drop

Native Wayland is the default. File drops use winit's data-device support. Text clipboard uses the
same data device so compositors such as Hyprland deliver both.

The repository temporarily carries upstream backports for this; see `patches/REMOVAL.md` before
updating winit or egui. If a compositor misbehaves, force XWayland for one launch:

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

Scans run in the background. The progress bar shows found/total files, indexed and unchanged counts.
The total is counted before tag reading starts, so the bar may pause while that first pass walks the
folder. Unchanged files are skipped quickly; first-time tag reading takes longer. Stop after the
current file with the X beside the spinner in Settings → Track options or the toolbar.

## Restore a library

If the library database is damaged or a bulk operation went wrong, open **Settings → Track options →
Restore…** and pick a backup. A safety backup of the current database is written next to the others
before the swap. Stop indexing first; restore refuses while a scan is running.

If the app cannot start, the backups are plain SQLite files in the data directory's `backups/`
folder and can be copied over `library.db` while MusicWasp is closed.

## Reset settings

Delete `settings.json` from the data directory. To start with a completely fresh library, remove the
data directory. Audio files are never deleted by MusicWasp.

## Invalid skins.json

A malformed `skins.json` is ignored and the built-in skins remain available. Check the JSON syntax,
then press **Reload skins** in Settings (or restart). Colour values must be `#rrggbb` or
`#rrggbbaa`.

## Translation missing

English is the fallback catalogue. Add the missing key to `assets/i18n/*.json` or use an English
fallback until it is translated.

## Files renamed outside MusicWasp

Rows whose path vanished are listed in **Library hygiene → Missing files**. Run **Possible renames →
Find renames** to preview matches against files that still exist; applying keeps ratings and play
history. Nothing is deleted by the preview.

## File organizer

A `collision` row means the target already exists or two tracks render to the same path. Adjust the
pattern or rename the conflicting file; the organizer never overwrites.

If undo reports an occupied original path, move the file that took it and run undo again. Failed
moves stay in `moves-undo.json`. Empty source folders are left behind by design.

## Lyrics do not appear

- The panel must be open: use the quotes button in the transport bar, the main menu or Now Playing.
- The `.lrc` file must sit beside the audio file and share its base name; `.LRC` also works.
- Check that the timestamps are valid (`[mm:ss.xx]`, `[mm:ss.xxx]` or `[mm:ss:xx]`). A file with
  invalid timestamps still loads as plain text, without highlighting.
- Embedded tag lyrics are only used when no sidecar exists.
- Radio and podcast streams do not have local lyrics; the panel shows a placeholder.
- Use the reload button in the panel header after editing a sidecar file.

See [Lyrics](Lyrics).

## Mini player

The mini player is a separate always-on-top window. Close it with its X button or toggle **Mini
player** in the main menu. The main library window keeps playing in the background.

## Tray icon missing

The Linux tray needs a StatusNotifierItem host. KDE Plasma, XFCE and Cinnamon provide one; on GNOME
install an AppIndicator extension. If the host is missing, MusicWasp disables the setting and reports
that the tray is unavailable. MPRIS controls keep working without a tray.

## Get help

Open an issue with:

- platform and desktop/compositor
- MusicWasp version
- whether native Wayland or X11 was used
- the relevant error text
- `MUSICWASP_DATA_DIR` isolation details, if used
