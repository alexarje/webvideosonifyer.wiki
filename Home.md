This wiki contains technical documentation for the [Web Video Sonifyer](https://alexarje.github.io/webvideosonifyer/) web app.

### Pages

- **[Overview](Home)**: high-level overview and links
- **[Architecture](Architecture)**: modules, data flow, timing
- **[Motion extraction](Motion-extraction)**: frame differencing and motion vectors
- **[Audio synthesis (iFFT)](Audio-synthesis-iFFT)**: spectrum mapping, iFFT, overlap-add
- **[Gating + dynamics](Gating-and-dynamics)**: silence threshold, envelopes, loudness behavior
- **[Stereo panning](Stereo-panning)**: horizontal motiongram and equal-power panning
- **[Performance + tuning](Performance-and-tuning)**: trade-offs and tips

### Source code pointers

Most of the implementation lives in:

- `src/app.js`: webcam capture, motion extraction, motiongram rendering, AudioWorklet synth (inline)
- `index.html`: UI (controls + canvases)
