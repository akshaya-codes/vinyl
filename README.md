# Vinyl 🎧

**Your memories have a soundtrack.**

Vinyl is a personal digital memory journal that turns life's moments into a record collection. Each memory has its own mood, story and soundtrack. You file memories into mood playlists, give each one a song, and come back to them later through time, music and nostalgia.

**[Live demo →](https://akshaya-codes.github.io/vinyl/)** It opens with sample memories, and everything you add stays in your own browser.

![Vinyl home: profile, mood playlists and a row of records](docs/home.png)

## The idea

Vinyl was our entry to **Reframe**, a UI/UX challenge run by Pixelate, the design club at VIT. The brief was to take an existing website, turn it into a completely different product, and keep its core visual identity.

We took a music-streaming app (Spotify) and turned it into a memory journal:

| Music-streaming app | Vinyl                                    |
| ------------------- | ---------------------------------------- |
| Playlists           | Mood playlists (Late Nights, Good Days…) |
| Tracks / albums     | Memories, shown as vinyl records         |
| Now Playing bar     | "Now Remembering" bar                    |
| Queue               | Memory queue you can reorder             |
| Liked Songs         | Favourites                               |

The dark theme, green accent, sidebar and bottom player stay recognisable. What you're browsing is your own life instead of a music library.

## Features

- **Write memories** with a title, date, time, mood, place, people, tags and the story itself.
- **Soundtrack:** attach a song and artist to any memory, plus an optional Spotify or YouTube link. With no link, "Find it" searches Spotify for the song.
- **Mood playlists:** six built-in moods, plus custom moods with your own name, description and cover gradient.
- **Records that spin:** memories appear as vinyl records that spin when you hover over them, labelled in their mood's colour.
- **Now Remembering:** step through memories with previous and next like tracks, or open the queue to reorder what comes up next.
- **Find anything:** search across titles, stories, people, places, tags and songs. Filter by mood, tag or date range, and sort by newest, oldest, recently edited or A–Z.
- **Favourites and archive:** archive memories without deleting them, then restore them or delete them for good.
- **Your profile:** click the name on the home page to set your own.
- **Works on phones:** a bottom tab bar replaces the sidebar on small screens. Escape closes any open dialog.

<p align="center">
  <img src="docs/memory.png" alt="A memory open in Vinyl, with its soundtrack card" width="68%">
  &nbsp;
  <img src="docs/mobile.png" alt="Vinyl on a phone" width="22%">
</p>

## Run it

Open the [live demo](https://akshaya-codes.github.io/vinyl/), or clone the repo and open `index.html` in a modern browser. There's no build step and no server. React 18, Tailwind CSS, Babel and Google Fonts load from public CDNs, so you need an internet connection.

```bash
git clone https://github.com/akshaya-codes/vinyl.git
cd vinyl
open index.html   # macOS. On Windows: start index.html
```

## Your data

Memories, moods and your profile name are saved in your browser's `localStorage` under the key `reframe.v1`. Nothing is sent to a server, and nothing is synced to Spotify. They're only available in the same browser on the same device, and clearing site data erases them. **Settings → Reset** brings back the sample memories.

Song links are only shown if they start with `http://` or `https://`, so a pasted `javascript:` link can't run.

## Tech

A single HTML file: React 18 function components and hooks, compiled in the browser by Babel standalone and styled with Tailwind CSS plus a few hand-written CSS animations (the spinning records, film grain and modal transitions). It uses Fraunces and Inter fonts and inline SVG icons.

## Team

Built as a two-person team for Reframe (Pixelate, VIT) by:

- **Akshaya Rajan** ([@akshaya-codes](https://github.com/akshaya-codes))
- **Faaz Shabeer** ([@Faaz-Codes](https://github.com/Faaz-Codes))

## License

[MIT](LICENSE). Spotify is a trademark of Spotify AB. Vinyl is an unofficial design exercise and isn't affiliated with Spotify.
