# signal/loss

personal site for [izzi3m](https://izzi3m.izpz.studio) — pirate radio station that decays the longer you listen.

click to tune in. music plays in shuffled order. 33 artworks cycle as a carousel. an audio-reactive gradient pulses with the bass. over 5 minutes, the whole transmission decays: text dissolves into block characters, images desaturate and jitter, the signal counts down to zero. refresh resets everything.

**the site is the music.**

---

## stack

plain HTML/CSS/JS — no frameworks, no build step.  
Web Audio API for real-time frequency analysis.  
single self-contained `index.html`.  
served via Nginx (Docker).

---

## structure

```
/
├── index.html          ← everything (HTML + inlined CSS + inlined JS)
├── img/                ← 33 artworks
├── audio/              ← 12 tracks (mp3)
├── broadcast-log.json  ← transmission history
└── Dockerfile
```

---

## run locally

```bash
docker build -t signal-loss .
docker run -p 8080:80 signal-loss
```

open `http://localhost:8080`

---

## self-hosted

deployed on Hetzner VPS via [Coolify](https://coolify.io).  
Traefik handles SSL. DNS via Cloudflare.  
live at [izzi3m.izpz.studio](https://izzi3m.izpz.studio)

---

## Daily Signal Automation

A cron job runs at 04:00 Athens time (01:00 UTC) on the VPS hosting the site.
Each morning it recalculates the broadcast parameters and rewrites the
`SIGNAL_CONFIG` block in `index.html` directly — no rebuild, no redeploy.

What changes daily:
- **Signal strength** — day-of-week baseline + random jitter (weakest on Saturday, strongest on Tuesday)
- **Decay flavour** — cycles through `chromatic`, `structural`, `textual`, `interference`, `mixed`
- **Decay duration** — derived from signal strength (stronger signal = slower decay)
- **TX counter** — increments each broadcast

The site behaves differently depending on when you visit. Tuesday's station is strong.
Saturday's station is already half-broken when you arrive.

Logs are appended to `broadcast-log.json`.

---

## license

music and artwork © izzi3m — [Creative Commons BY-ND](https://creativecommons.org/licenses/by-nd/4.0/)
