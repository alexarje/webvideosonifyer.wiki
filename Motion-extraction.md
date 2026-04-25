## Motion extraction

The app uses a simple, fast motion metric: **frame differencing**.

### Processing resolution

For performance and stability, the webcam frame is downscaled to a fixed processing size (see `PROC_W` / `PROC_H` in `src/app.js`) before analysis.

### Per-pixel difference

For each pixel, compute an approximate luminance-weighted absolute RGB difference:

\[
d = \frac{0.2126 | \Delta R | + 0.7152 | \Delta G | + 0.0722 | \Delta B |}{255}
\]

This is accumulated into two 1D motion vectors:

- **Row motion vector** (Y): sum across x for each y row, then average by width
- **Column motion vector** (X): sum across y for each x column, then average by height

Both vectors are then:

- multiplied by **Frame diff gain**
- thresholded by **Motion floor (noise gate)**
- clamped to \([0,1]\)
- exponentially smoothed by **Smoothing (motiongram)**

### Mirror mode

If **Mirror video** is enabled, the preview canvas and the processing canvas are both mirrored, so:

- what you see matches what the analysis “sees”
- the left/right panning stays consistent with the displayed image

