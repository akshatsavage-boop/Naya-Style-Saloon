# नयाँ स्टाइल हेयर कटिङ सैलुन — Naya Style Saloon

A browser radio for the Nepali 90s, built as a 1998 shop homepage running on a CRT monitor.

Pull up a chair. The tube light stutters on, the marquee scrolls, and the songs that played in every neighbourhood barbershop start on side A.

**Live:** _add your Vercel / Cloudflare Pages URL here_

---

## What this is

A single static HTML file. No build step, no framework, no dependencies beyond two Google Fonts. Open `index.html` in any browser and it runs.

The whole thing is one page because that's what 1998 was: beveled borders, a visitor counter, a scrolling marquee, "Best viewed in 800×600," and a guestbook link that goes nowhere.

## Running it locally

Open `index.html` in a browser. That's the whole setup.

If you want a local server (needed once you switch on real YouTube playback):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Adding songs

Every track lives in the `TRACKS` array near the bottom of `index.html`:

```js
const TRACKS = [
  { t:'परेली', a:'१९७४ ए.डी.', len:'4:32', secs:272, id:'' },
];
```

| Field  | What it is |
|--------|-----------|
| `t`    | Song title, in Devanagari |
| `a`    | Artist |
| `len`  | Display duration, `M:SS` |
| `secs` | Same duration in seconds — drives the progress bar |
| `id`   | The YouTube video ID (the part after `watch?v=`) |

**The current list is placeholder.** Every title and artist pairing needs verifying before this ships.

## Switching on real playback

The file ships in demo mode so the interface can be seen working without any video IDs.

1. Fill in a real `id` for every track
2. Set `DEMO_MODE = false`
3. Uncomment the YouTube IFrame API tag at the bottom of the file
4. Uncomment the `onYouTubeIframeAPIReady` function

### Why the player stays visible

The YouTube player sits inside the mirror at low opacity. That's deliberate, not decoration — YouTube's terms require the embedded player to remain visible and unobscured. Hiding it is the thing that eventually gets these sites taken down. Here the constraint becomes the reflection in the glass.

Nothing is self-hosted. Every song streams from its rights holder's own channel, and they keep the play count.

## Contributing songs

This is the part that actually matters, and it can't be done alone.

**What played in your barbershop?** Open an issue titled with the song name and include:

- Title and artist
- A YouTube link, preferably to the official channel
- Roughly which years you remember hearing it
- Where — Kathmandu, Pokhara, Biratnagar, a village shop

Nepali and Hindi both belong here. The mix is the memory; a purely Nepali playlist would be a false one.

## Deploying

Static file, so anything works. Two notes from experience:

- **Vercel Hobby** is fine for testing, but it's non-commercial only and pauses the deployment when you cross 100 GB rather than billing you — meaning the site goes dark exactly when it's trending.
- **Cloudflare Pages** has no bandwidth cap on free. Use it for anything public-facing.

## Credits

Wall colours, price boards and calendars sampled from real shops. If you photograph one, credit the shop by name.

## Licence

Code is MIT. The music is not — it belongs to its artists and labels, and this project only ever embeds their official uploads.
