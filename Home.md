# MusicWasp

A native music manager and player for **Linux, Windows and macOS**. One binary, no Electron, no web view.

- Website: <https://giwisoft.github.io/music-wasp/>
- Source: <https://github.com/GiwiSoft/music-wasp>
- Releases: <https://github.com/GiwiSoft/music-wasp/releases>

![MusicWasp](https://raw.githubusercontent.com/GiwiSoft/music-wasp/main/docs/screenshot.png)

## What it does

- incremental background scanning of 18 audio formats
- genre, artist and album browser with advanced search and saved searches
- star ratings, play/skip counts, listening history filters and history sorting
- persistent track columns, compact rows and album-art rows
- native playback with gapless joins, crossfade, ReplayGain, EQ and output selection
- tag editing, batch tag actions, MusicBrainz auto-tagging and undo
- album grid with artwork fetch, replacement and sidecar covers
- manual and smart playlists, nested playlist folders and M3U import/export
- rename reconciliation for missing files, with a dry-run preview
- tag-based file organizer with preview, collision detection and undo
- English, French, German and Spanish UI
- fifteen skins, custom JSON themes, background images, a live colour editor and high-contrast mode
- compact always-on-top mini player and optional Linux tray controls
- Linux MPRIS2 controls and native Wayland drag-and-drop
- podcast subscriptions and internet radio streams
- synchronized .lrc lyrics with auto-scroll and click-to-seek
- MilkDrop visualizer with bundled presets, shuffle, Now Playing background and fullscreen

## Documentation

- [Installation](Installation)
- [Getting Started](Getting-Started)
- [Library and Search](Library-and-Search)
- [Playlists](Playlists)
- [File Organizer](File-Organizer)
- [Tagging and Auto-tag](Tagging-and-Autotag)
- [Playback and Audio](Playback-and-Audio)
- [Lyrics](Lyrics)
- [Mini Player and Tray](Mini-Player-and-Tray)
- [Appearance and Accessibility](Appearance-and-Accessibility)
- [CLI](CLI)
- [Configuration](Configuration)
- [Architecture](Architecture)
- [Development](Development)
- [Troubleshooting](Troubleshooting)
- [Roadmap](Roadmap)

## Requirements

Linux needs Rust, ALSA headers and pkg-config. Windows needs the MSVC Rust toolchain. macOS needs
the Xcode command line tools. SQLite is bundled. See [Installation](Installation).
