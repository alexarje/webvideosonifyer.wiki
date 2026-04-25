## Performance and tuning

### CPU usage

Main CPU cost is:

- reading pixels (`getImageData`) on the processing canvas
- per-pixel differencing
- iFFT synthesis (in the AudioWorklet)

### Controls that affect performance

- **FFT size**: larger \(N\) increases worklet cost and latency.
- **Columns per second**: higher analysis rate increases pixel processing and message traffic.

### Suggested starting points

- **Frequency band**: 80–800 Hz (less harsh)
- **Columns per second**: 20–30 (smooth but manageable)
- **FFT size**: 1024 (good balance)
- **Silence threshold**: start low, increase until quiet when still

### Common issues

- **Flicker/noise triggers sound**: raise “Motion floor” and/or “Silence threshold”, increase smoothing.
- **Choppy audio**: lower analysis rate and/or FFT size.

