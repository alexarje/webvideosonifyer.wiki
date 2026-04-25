## Audio synthesis (iFFT)

The audio engine turns a motion vector into sound by treating it as a magnitude spectrum and performing an **inverse FFT**.

### Overview

For each analysis tick, we create a spectrum:

- Choose an FFT size \(N\) (power of 2)
- Select a frequency band \([f_\text{min}, f_\text{max}]\)
- For each bin \(k\) inside that band:
  - pick a magnitude from the motion vector
  - assign a random phase
  - enforce conjugate symmetry so the iFFT result is real-valued

Then:

- iFFT → time-domain frame
- multiply by a Hann window
- overlap-add frames into a ring buffer

### Frequency range mapping

The app restricts synthesis to a user-selected frequency range (UI: “Min frequency / Max frequency”). Bins outside the range are left at 0 to reduce harshness and to make the mapping more controllable.

### “Bottom = low frequency” mapping

Motion values are mapped to bins such that **low frequencies correspond to the bottom of the motiongram display** (larger row index).

### Random phase

Random phase makes the output more noise-like/complex and avoids some fixed-phase artifacts that can sound like a constant tone. It also means the synthesis is “texture-like” rather than pitch-stable.

### Overlap-add

Short iFFT frames are windowed and overlap-added to form a continuous output stream. This avoids clicks and makes the synthesis behave like a streaming process rather than discrete bursts.

