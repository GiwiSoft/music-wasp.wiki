# Library and Search

## Library scanning

MusicWasp indexes audio metadata into SQLite with `lofty`. Supported formats include MP3, FLAC, OGG,
Opus, M4A, AAC, WAV, WavPack, APE, WMA, AIFF, Musepack, TAK and DSF.

Scans are incremental:

- existing paths are loaded once into a path to `mtime + size` map
- unchanged files are skipped without re-reading tags
- changed and new files are read and committed in batches
- progress and cancellation are available from Settings

The scan worker uses its own SQLite connection, so the UI remains usable while indexing.

## Browsing

The column browser filters by genre, artist and album. A column selection and search query are
ANDed.

## Advanced search

Fields:

- `title`
- `artist`
- `album`
- `albumartist` / `album_artist`
- `genre`
- `format`
- `year`
- `track` / `trackno`
- `disc` / `discno`
- `duration` / `length`

Text fields match substrings. Prefix a text value with `=` for an exact match.

Examples:

```text
artist:"radiohead" year:1997
genre:rock year:>=1990
album:"OK Computer" track:1
year:1990..1999
title:=Airbag
format:flac
```

Numeric fields accept `=`, `>`, `>=`, `<`, `<=` and `..` ranges. Plain text is ANDed with the field
filters. Unknown fields remain plain text.

## Saved searches

Use the bookmark button beside the search box:

- **Save current search…**
- click a saved entry to apply it
- right-click an entry to edit or delete it

Saved searches are stored in the library database.

## Ratings and history

The Rating column shows five clickable stars. Clicking a star sets the rating; clicking the current
rating clears it. The now-playing view also exposes stars.

Playback updates:

- `rating`
- `play_count`
- `skip_count`
- `last_played`

The main menu has:

- **Sort by** rating, play count, last played or date added
- **Play history** filters for **Never played** and **Not played in 90 days**

## Library hygiene

Main menu → **Library hygiene** lists:

- tracks whose files no longer exist
- groups sharing normalized artist, title and album

Removing entries only deletes database rows. Audio files are never deleted, and playlist entries
cascade with the removed rows.

## Missing files and duplicates

Use hygiene to find stale rows before reorganizing a music directory. Files can be re-imported by
scanning their folder again.
