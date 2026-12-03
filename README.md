# Living ASCII Portrait

Turn a selfie into an animated ASCII-art portrait in the browser.

- Characters rain in and settle into your face, then the view slowly zooms in
- Background removed automatically (MediaPipe selfie segmentation, runs locally — your photo is never uploaded)
- Face gets its own contrast so eyes, brows and mouth stay clear
- Hover for a soft glow, click for a soft wave

## Use

Open `index.html` through any local web server (e.g. Laragon, or `python -m http.server`) and click **choose selfie**.
Needs internet the first time to load the background-removal model; without it the full photo is shown.

Tweak `CELL`, `FEATURES`, `FACE_GAMMA`, `WAVE_*` and `HOVER_*` at the top of the script.
