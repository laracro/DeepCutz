# DeepCutz

A daily music trivia game where rare answers win.

- 7 questions a day (tracks A1–B3), one answer each, 30 seconds per track.
- Any correct answer scores; the fewer players likely to name it, the more points (up to 100 per track, 700 total).
- Tiers: 📻 Hit · 💿 B-Side · 🔥 Deep Cut · 💎 Holy Grail · 🔇 Miss.
- Questions span genres, decades and countries: albums, song titles, chart #1s, Grammys, classical, jazz, hip-hop, metal, reggaeton and more.
- "Jam session" mode plays a random set any time.
- One hint per track (halves that track's points).
- Streaks and stats for daily games, saved on the device.
- Share your result as an emoji row or as a record-shaped image.
- "Did you mean…?" suggestions for near-miss answers, and optional sound effects.

## Run it

It's a single static file. Open `index.html` in a browser, or host it on any static host (e.g. GitHub Pages).

## Notes

Every question is either closed (a complete answer set, like the tracks on one album or a band's members) or broad with a list of roughly 100+ answers, so correct answers are rarely rejected.


Rarity percentages are hand-estimated, not from real player data. Questions live in the `CRATE` array in `index.html`; each answer line is `weight Title|alias|alias ~ Artist`.

## Analytics (optional)

DeepCutz can report anonymous usage to [GoatCounter](https://www.goatcounter.com) (free, no cookies, no personal data).

1. Sign up at goatcounter.com and pick a code, e.g. `deepcutz` (your dashboard will be `https://deepcutz.goatcounter.com`).
2. In `index.html`, set `const GOATCOUNTER = "deepcutz";` (your code) and push.

Besides page views, it records events such as `play-daily`, `finish-daily`, `score-400s`, `answer-grail`, `hint`, `skip`, `timeout`, `suggest-yes`, `copy-image`, `sound-on`, and per-question `q-skip/<question>` and `q-miss/<question>` so you can see which questions players skip or get wrong most.
