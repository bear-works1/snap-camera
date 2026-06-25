# Snap — Hands-Free Camera

A single-file, fully client-side web camera app. Camera + mic enable a live
preview and voice-triggered capture; geolocation stamps city and coordinates
onto photos and videos. **Nothing is uploaded — all media stays on the device.**

## Features
- Photo and video capture with a selectable countdown timer (now → 1 min)
- Hands-free voice triggers (`snap`, `cheese`, `capture`, `record`, …) where supported
- Front/back camera flip with correct mirroring per camera
- Gyroscope video stabilization and horizon lock (iOS motion permission aware)
- Geo stamp burned into photos and overlaid on videos
- Keyboard shortcuts on desktop (Space = capture/stop, Esc = cancel)
- iOS/iPadOS PWA-ready (add to home screen), safe-area aware

## Run
Open `camera-app.html` in a browser over **HTTPS** (camera, mic, and motion
sensors require a secure context). For local testing:

```bash
npx serve .
# then open the https URL it prints, or use a tunnel for device testing
```

## Notes
- Voice commands rely on the Web Speech API and are unavailable in Safari; the
  UI falls back to the button / Space bar automatically.
- No backend, no API keys, no analytics.
