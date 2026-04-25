## Stereo panning

The app derives stereo position from where motion occurs in the image.

### Horizontal motion vector

In addition to the main row motion vector (Y), we compute a **column motion vector (X)**: one value per x-column (averaged across rows).

This is shown as the secondary visualization canvas (`motiongramX`).

### Pan value

We compute left vs right motion energy:

- \(L = \sum_{x < W/2} v_x\)
- \(R = \sum_{x \ge W/2} v_x\)

Then pan is:

\[
\text{pan} = \frac{R - L}{R + L + \epsilon}
\]

So:

- motion mostly on the **left** → pan near \(-1\)
- motion mostly on the **right** → pan near \(+1\)

### Equal-power panning

Stereo output uses equal-power panning (to keep perceived loudness more consistent):

- map pan \([-1,1]\) to angle \([0,\pi/2]\)
- \(g_L = \cos(\theta)\), \(g_R = \sin(\theta)\)

Pan is smoothed in the worklet so it doesn’t jump abruptly.

