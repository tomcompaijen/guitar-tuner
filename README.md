# Guitar Tuner 🎸

A clean, standalone browser guitar tuner for **standard tuning (E A D G B E)**.
It listens through your microphone, detects the pitch of the plucked string,
and tells you whether to **tighten** or **loosen** it.

- Pure HTML/JS/CSS — no build step, no dependencies.
- Web Audio API + autocorrelation pitch detection.
- Auto mode (picks the nearest string) and manual mode (lock onto one string).

## Run it
The microphone only works over **https** or **localhost** — opening
`index.html` directly with `file://` will be blocked by the browser.

Local test:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy on Netlify
Connect this repository to Netlify and deploy. No build command is needed;
`netlify.toml` already sets the publish directory to the repo root.
