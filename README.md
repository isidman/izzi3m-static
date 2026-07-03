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

## license

music and artwork © izzi3m — [Creative Commons BY-ND](https://creativecommons.org/licenses/by-nd/4.0/)