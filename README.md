![Slime Music](banner.jpg)

# Slime Music

**Slime Music** is a free Android music player APK. Stream songs in
hi-quality with **no login and no ads** — just open the app and play.

## Download

Get the latest APK from the [Releases](https://github.com/unbeatabletrickz4-debug/slime-music/releases)
page. Android 8.0 or newer. Installing a newer version over an older one
keeps your playlists, Liked Songs and history.

## Features

- **No account, no sign-in, no ads** — nothing to set up
- **Hi-quality streaming** from two music catalogs; whichever source is
  faster and better for a song is the one that plays
- **Hinglish lyrics** for Indian and Pakistani songs, with word-by-word
  karaoke highlighting where available
- **Home feed that learns your taste** — pick your music types on first
  open, then Daily Mix and "Because you listened to…" rows update from
  what you actually play
- **Search filters** — All, Songs, Albums, Artists and Playlists
- **Playlists, Liked Songs, Recently Played**, downloads and cached
  songs for offline listening
- **Background play** with notification controls, queue with drag to
  reorder, shuffle, repeat, AutoPlay, sleep timer, crossfade and
  equalizer
- Album-art-matched Now Playing screen with swipe gestures everywhere

## Web player (optional)

This repository also contains a small web version of the player
(`server.py` + `index.html`). Paste a link or search, and play audio in
your browser; your queue is saved in the browser's local storage.

```bash
pip install -r requirements.txt
python server.py
```

Open http://localhost:8000 (custom port: `PORT=9000 python server.py`).

> For personal use with content you have the right to play. Some sites
> may require sign-in cookies in some regions.
