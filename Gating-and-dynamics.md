## Gating and dynamics

### Silence threshold

The app is designed to be **quiet when you’re still**.

Each analysis tick, the UI thread computes a motion “level” from the row motion vector (a peak-weighted metric so sparse motion still counts). That value is sent to the audio worklet.

In the worklet:

- If motion level is below the **Silence threshold**, output is gated toward 0.
- If motion level is above the threshold, output gain increases smoothly.

### Smoothing / envelopes

Two smoothing mechanisms are used:

- **Motion smoothing**: exponential smoothing applied to the motion vectors before they reach audio
- **Audio envelope smoothing**: the worklet applies an attack/release envelope to avoid clicks when gating opens/closes

### Loudness control

The “Motion → loudness” control scales the final gain. Motion energy also influences gain so stronger motion tends to get louder (within a safe cap).

