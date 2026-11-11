# Playback and Audio

![MilkDrop visualizer](https://raw.githubusercontent.com/GiwiSoft/music-wasp/main/docs/visualizer.png)

## Transport

- play / pause / stop
- next / previous
- seek
- volume
- repeat off / all / one
- shuffle
- gapless preloading
- 1–12 second crossfade

Playback runs on its own audio thread. The UI reads atomic snapshots and sends commands over a
channel, so a slow or missing audio device does not freeze the interface.

## Queue

The right-hand **Up Next** panel shows the current track and upcoming queue. You can:

- click an entry to jump
- drag to reorder upcoming entries
- right-click to remove
- clear everything after the current track

Track context menu also offers **Play next** and **Add to queue**.

## Lyrics

The right-hand **Lyrics** panel follows the current local track. Synchronized `.lrc` files highlight
the active line, auto-scroll and support click-to-seek; embedded tag lyrics and plain text are also
shown. Toggle it from the transport bar, the main menu or the Now Playing screen. See
[Lyrics](Lyrics).

## Output devices

Settings → Track options lists available output devices. Switching devices keeps the current track and
position where possible.

## ReplayGain

MusicWasp applies:

- `REPLAYGAIN_TRACK_GAIN`
- `REPLAYGAIN_ALBUM_GAIN`

Choose album gain preference in Settings.

## Equalizer

`Ctrl+E` opens the 10-band peaking EQ with preamp, live curve, eight presets and bypass. Changes
apply to the running track immediately and are stored in `settings.json`.

## Listening history

- starting a track increments `play_count` and updates `last_played`
- manually moving to another track increments `skip_count`
- natural completion and gapless advancement do not count as skips

Ratings and history can be used in sorting, filters and smart playlists.

## ListenBrainz

Enable scrobbling in Settings → Track options and paste a user token. The token is stored in the OS
credential store (see [Configuration](Configuration)). MusicWasp submits:

- playing now when a track starts
- a single listen after 50% or four minutes

No developer API key is needed.

## Mini player

Main menu → **Mini player** opens a compact always-on-top window with the current track, seek bar
and transport buttons. See [Mini Player and Tray](Mini-Player-and-Tray).

## MPRIS2 on Linux

MusicWasp registers `org.mpris.MediaPlayer2.musicwasp`. Desktop media keys, GNOME/KDE controls,
lock-screen controls, `playerctl` and Bluetooth headset buttons work without configuration.

```bash
playerctl --player=musicwasp play-pause
```
