## Architecture

Web Video Sonifyer is a single-page static app. There is no build step and no external runtime dependencies.

### Components

- **UI / rendering**: `index.html` + `<canvas>` elements
- **Video capture**: `navigator.mediaDevices.getUserMedia(...)`
- **Motion analysis**: downscaled offscreen canvas + `getImageData()`
- **Audio synthesis**: inline **AudioWorklet** (created dynamically in `src/app.js`)

### Data flow (per analysis tick)

1. A new video frame is drawn to a small processing canvas (downscaled).
2. We compute **frame difference** vs the previous frame (per pixel).
3. The per-pixel differences are accumulated into:
   - **Row motion vector** (one value per y-row): used for the primary motiongram + audio spectrum mapping
   - **Column motion vector** (one value per x-column): used for a secondary motiongram + stereo panning
4. UI canvases scroll and draw the newest “column” at the right edge.
5. The motion vector + derived features (motion level, pan) are posted to the AudioWorklet.
6. The worklet synthesizes a short iFFT frame and overlap-adds it into an internal ring buffer.
7. The audio callback outputs audio continuously, applying equal-power panning in stereo.

### Timing

- The app renders the camera preview at the browser’s animation rate (via `requestAnimationFrame`).
- Motion vectors are computed at an **analysis rate** (slider: “Columns per second”), decoupled from draw rate.
- Audio synthesis produces short frames at the current `AudioContext.sampleRate`.

