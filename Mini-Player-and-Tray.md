# Mini Player and Tray

## Mini player

The mini player is a compact always-on-top window for keeping playback visible outside the library.

Open it from the main menu (`☰`) → **Mini player**, or enable **Settings → Look and feel → WINDOW → Mini
player (always on top)**. Closing the window turns the setting off again.

It shows:

- title, artist and album
- position, duration and a seek slider
- previous, play/pause and next
- a button to focus the main window and a close button

The window is 330×142 by default, not resizable, and stays above other windows. It follows the active
skin.

## Linux tray icon

The tray icon is optional and Linux-only. Enable it with **Settings → Look and feel → WINDOW → Tray icon**
or the matching main-menu entry.

The icon needs a StatusNotifierItem host, which most Linux desktops provide through KDE Plasma,
XFCE, Cinnamon, or a GNOME extension such as AppIndicator. Without a host the setting turns itself
off and the status bar reports that the tray is unavailable.

Menu entries:

- now playing line
- Play / Pause
- Next and Previous
- Show MusicWasp (also focuses the main window on left click)
- Mini player (checkable, creates or closes the compact window)
- Quit

A middle click toggles play/pause. The icon and tooltip follow the current track.

Tray and mini-player state are stored in `settings.json`.
