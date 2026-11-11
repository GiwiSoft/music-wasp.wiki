# Tagging and Auto-tag

![Tag editor](https://raw.githubusercontent.com/GiwiSoft/music-wasp/main/docs/tag-editor.png)

![Auto-tag by album](https://raw.githubusercontent.com/GiwiSoft/music-wasp/main/docs/autotag.png)

## Properties editor

Select one track and press **Edit properties** (`Ctrl+F2`). Editable fields:

- title
- artist
- album
- album artist
- genre
- year
- track number
- disc number
- volume (ReplayGain)

The volume field is a per-track gain in dB, written as `REPLAYGAIN_TRACK_GAIN`. Tick the checkbox and
drag the value to set it; unticking clears the tag. Playback applies it when **Apply ReplayGain tags**
is enabled in Settings.

Changes are written through `lofty` and the library row is refreshed from the file.

## Batch editing

Select several tracks and open the properties editor:

- shared values are pre-filled
- empty fields are left unchanged
- only written fields touch every file
- the ReplayGain checkbox is left off by default, so existing per-track gain stays unchanged
- every write keeps a pre-write snapshot for Undo

## Batch actions

The batch action panel writes immediately:

- auto-number tracks per disc
- normalize title case, lowercase or UPPERCASE
- clear one chosen field
- copy a field from the first selected track

All batch actions share the same undo snapshot.

## Undo

The last tag write can be restored from:

- the tag dialog
- main menu → **Undo last tag write**
- the counter-clockwise toolbar action when available

The undo snapshot includes metadata and embedded artwork.

## Auto-tag by album

Select an album's tracks and open **Auto-tag**:

1. search MusicBrainz by artist and album
2. choose the correct release
3. review the file-to-release-track mapping
4. override individual rows or skip files
5. apply

Matching uses disc/track numbers, titles and durations before falling back to file order. Applying
writes title, artist, album, album artist, year, genre, track and disc numbers. The front cover is
embedded by default.

MusicBrainz requests respect its one-request-per-second rule and retry/backoff behavior. Custom API
bases can be supplied for testing with `MUSICWASP_MUSICBRAINZ_API` and `MUSICWASP_COVERART_API`.
Release builds ignore these variables, so a stray environment value cannot redirect requests or send
the AcoustID key elsewhere. Debug builds (`cargo run`, `cargo test`) honour them.

## AcoustID identification

If the album's tags are missing or wrong, **Identify with AcoustID** fingerprints the longest
selected track with the built-in pure-Rust Chromaprint implementation and looks the release up by
audio fingerprint:

1. select the album's tracks and open **Auto-tag**
2. press **Identify with AcoustID**
3. pick a release from the results and apply

No `fpcalc`, FFmpeg or other external program is required. MusicWasp decodes the file with its own
decoder and fingerprints it in-process on both Linux and Windows.

Release builds receive the free AcoustID application key from the GitHub `production` environment
secret `ACCOUSTID_APIKEY`. Local builds read an uncommitted `.env` at the repository root; copy
`.env.example` and fill in the value.

Fingerprints are sent to AcoustID only when **Identify with AcoustID** is pressed. The key is an
application identifier, not a user credential.

## Cover tools

The album grid provides:

- fetch missing cover from the Cover Art Archive
- replace cover from a local image
- embed the cover into every track in the album
- save a `cover.jpg` sidecar

The now-playing view uses embedded artwork first, then common sidecar names such as `cover.jpg` and
`folder.png`.
