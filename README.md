# ∞ JapMala — Sita Ram

JapMala is a minimal, saffron-themed mantra Jap counter with a centered glowing infinity symbol with sound from the **Krishna Das Sita Ram YouTube video**.

**Original video:** https://www.youtube.com/watch?v=c3K1BWeIZyo

**Website:** https://abhikakadiya2301.github.io/japmala/

## Features

- Playing and counting stay locked until you choose a target on each visit.
- Control icons from [Lucide](https://lucide.dev) (ISC license), inlined.
- Completed Japs (left) and target (right) are drawn inside the infinity loops and resize to fit.
- Quick targets: 11, 21, 51, 100, 108, 1008, or custom.
- Play, mute and volume buttons under the infinity. Sound comes from the YouTube IFrame player.
- The video is hidden by default; Settings → **Show YouTube video** brings it back.
- Tap the infinity (or press Space) to count while paused, or to record exact markers during the first play.
- Animations on each Jap, a progress trace on the infinity, and petals at every mala and at the target.
- Per-browser local progress persistence.

**Policy note:** YouTube's [Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality) expects a visible player of at least 200×200px. Hiding it does not meet that requirement.

## Counting accuracy

The YouTube IFrame API exposes playback position but **does not provide audio-content recognition**.

- **Estimated mode (default):** Uses an initial, unverified **2.2 seconds per Jap** assumption. It is not aligned to verified chant repetitions and can overcount musical passages or be incorrect when the tune changes.
- **Calibrated estimate:** In Settings, press **Mark jap** at the end of two consecutive complete chants to set an estimated interval.
- **Exact markers:** In Settings choose *Exact markers*, then play the song from the beginning and mark the end of every actual Sita Ram repetition during the first full play. Saved timestamps are then reused on following loops. Accuracy depends on your manual timing.

Forward seeks do not add skipped Japs. YouTube embedding, looping, ads and background behavior are subject to YouTube and the browser.

## Local setup and deployment

Open `index.html` in your browser, or run:

```sh
python -m http.server 8000
```

Then visit http://localhost:8000.

For GitHub Pages: **Settings → Pages → Deploy from a branch → main → / (root) → Save**.
