# Daily Rhythm

A single-page daily routine tracker that works offline. It covers workouts, food, skin and hair care, and sleep, with boxes to tick through the day.

## What's inside

- A complete day, from waking up to sleep
- A weekly terrace workout plan, with advice on progressing safely
- A breakfast and food framework, with a fresh juice rotation
- Skin, hair and sleep routines
- A daily checklist

Ticks are saved in your browser's `localStorage`, so they stay on your device.

## Run it

There's nothing to install or build.

```bash
git clone https://github.com/thedirtyastro/daily-routine.git
cd daily-routine
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly also works, but offline support needs a web server.

You can add the page to your phone's home screen and use it like an app.

## Files

```
index.html      The whole app: content, styles and script
manifest.json   App name, colours and icon
sw.js           Offline cache
icon.svg        App icon
```

After changing the page, update the cache name at the top of `sw.js`. Otherwise returning visitors keep seeing the old version.

This is a personal routine, not medical advice.
