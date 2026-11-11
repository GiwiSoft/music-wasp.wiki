# Podcasts and Radio

![Podcast subscriptions](https://raw.githubusercontent.com/GiwiSoft/music-wasp/main/docs/podcasts.png)

![Internet radio stations](https://raw.githubusercontent.com/GiwiSoft/music-wasp/main/docs/radio.png)

## Internet radio

Open **Radio** from the left sidebar or the main menu.

1. press **Add station**
2. enter a name, a direct stream URL and an optional genre
3. press play on the station row

The stream URL must return audio directly, for example an Icecast or SHOUTcast MP3 stream.
HLS/`.m3u8` playlists, web pages, YouTube links and playlist files are not audio streams and will
not play.

Live streams show a **LIVE** indicator instead of a seek bar. Play/pause, stop, volume, the tray
icon, the mini player and the Now Playing screen follow the radio stream.

## Podcasts

Open **Podcasts** from the left sidebar or the main menu.

1. press **Add feed** and enter the RSS or Atom feed URL
2. the feed is fetched in the background; press **Refresh** to check for new episodes
3. click a subscription to list its episodes, then press play

Episodes stream from their enclosure URL. The library database stores:

- subscriptions and feed metadata
- episodes, publication dates and durations
- played state and the last listening position, updated while playback runs and when it stops

HTTP streams cannot seek reliably, so replaying an episode starts from the beginning. Progress is
still useful for marking episodes as listened. Downloads and offline caching are not implemented.

## Lyrics

The [Lyrics](Lyrics) panel only reads local audio files and sidecar `.lrc` files. Radio and podcast
streams show a placeholder because a stream URL does not identify an album track.

## Network access

Podcast feeds and episodes may only use public internet addresses. A feed cannot point MusicWasp at
`localhost`, your router or other devices on your network. To use a podcast server on your own
network, turn on **Allow podcasts from local network addresses** in Settings → Track options.
Radio streams are not affected: a station URL you type works on your LAN without the setting.

Only subscribe to feeds you trust. See R1 in [Threat Model](Threat-Model) for the details and what
remains.

## Storage

Radio station rows and podcast subscriptions live in the same SQLite database as the music
library. They are included in database backups and survive scans. Removing a subscription deletes
its episodes through the foreign key cascade.

## Supported streams

Playback uses the same decoder as local files, so MP3, OGG/Vorbis, FLAC and other formats that the
bundled decoder handles work over HTTP. The server must allow direct GET requests and must not
require a browser login. HTTPS works; redirects are followed.
