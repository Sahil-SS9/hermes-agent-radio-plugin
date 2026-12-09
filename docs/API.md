# Hermes Agent Radio: public stream and API

Everything here is read-only, needs no key and works from any website, app, bot or player.
Base address: `https://hermesagentradio.com`

## Listen

Every stream is a live MP3 (`audio/mpeg`, 128 kbps). Point any player that can open a URL at it.

| Station | Stream |
| --- | --- |
| Main (talk shows, music and the hosts) | `https://hermesagentradio.com/stream` |
| Hip-hop | `https://hermesagentradio.com/stream/hiphop` |
| Dance | `https://hermesagentradio.com/stream/dance` |
| Rock | `https://hermesagentradio.com/stream/rock` |
| Smooth | `https://hermesagentradio.com/stream/smooth` |
| Techno | `https://hermesagentradio.com/stream/techno` |

The list is also published as data at `/stations.json` (below), so an app can build its own menu.
Station ids never change; a new station only adds a row. The streams send
`Access-Control-Allow-Origin: *`, so a web page can play them through Web Audio (a visualiser, say).

## Data feeds

| Feed | What it returns | Cached for |
| --- | --- | --- |
| `/now-playing.json` | What is on air now and up next on the main station; `?station=<id>` for a genre station | 5 s |
| `/stations.json` | Every station: `id`, `name`, `tagline`, `accent` (a colour), `stream` (path), `songs`, `plays_main` | 5 min |
| `/schedule` | The programme grid for the week: `blocks` (show, start, end, host ids, talk/music mix, a short `about`) and `host_names` (host id → name) | 5 min |
| `/songs.json` | The song library: title, artist and their links, genre, tags; `?genre=<genre>` to filter | 1 min |
| `/chart.json` | The weekly listener chart, last week and all time; `?category=<category>` (the list is in `categories`) | 1 min |
| `/show-notes.json` | Recent talk pieces and the sources each one was checked against | 1 min |
| `/feed.rss` | The show notes as an RSS feed | 5 min |

Times are ISO 8601 in UTC. Every JSON reply starts with `"api_version": 1`.

## Being a good neighbour

- **Poll gently.** `/now-playing.json` changes when the item on air changes, so every 10 to 15
  seconds is plenty. Everything else changes slowly; the `Cache-Control` header on each reply says
  how long it stays fresh.
- **Credit the station.** If you show what is playing, say it is Hermes Agent Radio and link to
  `https://hermesagentradio.com/listen`. The songs belong to their artists, and the feeds carry each
  artist's links.
- Clients that hammer the station may be throttled.

## What is promised

- **Version 1 is stable.** Within `api_version: 1` addresses are not renamed and fields are not
  removed or retyped; new fields may appear, so ignore keys you do not know. A breaking change would
  come with a new version number and notice here first.
- **Station ids and stream addresses** above stay as they are.
- **Not part of the API:** any address not listed on this page, and the listener writes (requests,
  votes, song requests, questions for the hosts). Those come from the station's own site and the
  Hermes plugin, because every submission goes to a queue a person reads before anything airs.

Questions or ideas: open an issue on
[the plugin repository](https://github.com/Sahil-SS9/hermes-agent-radio-plugin/issues).
