# Harmonic Lab — harmonics & spectra, voice analysis, filter, noise & fricatives

Video walkthrough: https://youtu.be/ysGRJu2imYo

Single-file HTML, canvas, no libraries. A standalone copy is needed for the microphone, since artifacts on this account can't use the mic. The artifact supports "Load recording" instead.

## Synth features
- Fundamental f0: log slider 20–2000 Hz + number input, note name and cents.
- Harmonic amplitude bar chart (1–32 harmonics): drag bars or use sliders; Linear/dB toggle. Bars above Nyquist faded.
- Presets: Sine, Square, Sawtooth, Triangle, Hollow (odd), Reset (also set phases 0/π).
- Waveform panel (3 periods, ms axis, formula with phases).
- Fourier transform: 16384-pt FFT, Hann, dB/linear, linear/log Hz, hover readout.
- Audio: Web Audio PeriodicWave oscillator (amplitudes + phases), play/stop + volume.

## Voice input (v2)
- Microphone: getUserMedia with echo cancellation, noise suppression and AGC off; AnalyserNode fftSize 32768. Live view updates the bars, the waveform overlay (recorded vs rebuilt), the spectrum, f0, clarity and formants at ~25 fps.
- Capture (button or Space) freezes the last ~0.7 s and analyzes it. Play tone while live auto-captures first to avoid feedback.
- Load recording: decodes an audio file, auto-picks the loudest 0.6 s, overview strip to click another region.
- Analysis: YIN pitch (60–1000 Hz, threshold 0.15) on 7 segments → median; f0 refined by maximizing harmonic energy (±1.2%); per-harmonic least-squares sinusoid fit at exact n·f0 over a Hann window of whole periods (≥80 ms); amplitudes averaged across segments, phases from the loudest segment, with the origin shifted so the fundamental's phase is 0. H = clamp(floor(5000/f0), 8, 32). Amps normalized so the max = 1.
- Formants: F1 = strongest harmonic in 200–1000 Hz, F2 = strongest in max(F1+250, 650)–3000 Hz, refined by a parabolic fit in dB. Closest vowel uses Peterson & Barney averages (men's values if f0 ≤ 165 Hz, else women's). Rough guess only.
- "Play recording" plays the analyzed region, peak-normalized to match the synth's loudness.

## Filter (v3): source–filter model
- Signal chain: source → filter → output. The output is what plays, and what the waveform, Fourier transform and solid bars show. Outlined bars = the bars (the target vowel).
- Source: "All harmonics at max" (flat, all phases 0) or "Bars as set".
- Filter types: Vowel formants (cascade of 3 two-pole resonators F1–F3, each with frequency and bandwidth, gain 1 at 0 Hz, plus spectral tilt in dB/octave referenced to 100 Hz), and analog 2nd-order low-pass / high-pass / band-pass (cutoff + Q).
- How it's applied: for a steady tone, filtering = multiplying each harmonic by |H(n·f0)| and adding arg H(n·f0) to its phase. Output normalized so the loudest harmonic = 1. The filter curve (scaled by the same gain) is drawn on the harmonics chart and dashed on the FFT.
- Vowel presets: Peterson & Barney F1/F2/F3 (men's if f0 ≤ 165 Hz, else women's), bandwidths 80/100/160 Hz, tilt −6 dB/oct.
- Fit filter to vowel: fits F1–F3, B1–B3 and tilt so a flat source matches the bars in dB (overall gain ignored). Weights: harmonics above −35 dB = 1, above −50 dB = 0.5, quieter = 0.05 (otherwise the noise floor pulls F3 up). Coordinate descent from 3 seeds (peak-picked formants, nearest P&B vowel, 500/1500/2500). About 0.5 s.
- Filter is ignored during live mic view. Dragging bars is blocked while the source is flat.
- Test on synthetic /ɑ/ (true formants 730/1090/2440): fit found 719/1083/2494 Hz with 1.9 dB average error.
- The filtered output's phases come from the filter, not the voice, so its waveform looks different from the recording even when the harmonic strengths match.

## Noise & fricatives (v4): drawn filter on noise
- Panel at the bottom. Noise source: White / Pink (−3 dB/oct) / Brown (−6 dB/oct), both 0 dB at 100 Hz and below. Gaussian white noise, σ = 0.15, 4 s looped buffer.
- Drawn filter: 160 gain points (dB, −60 to +6) spaced evenly in log frequency 100 Hz–16 kHz; drag to draw (strokes interpolated between pointer positions). Tools: Smooth (2 passes of a 7-point average), Flat (no filter).
- Audio: noise → ConvolverNode (normalize off) with a 4096-tap FIR built by frequency sampling (magnitude = filter + colour in dB, zero phase, inverse FFT, centred, Hann window). On edits a new convolver is crossfaded in (15 ms), at most every 60 ms. Level = Noise level × Volume × 2. It can play together with the tone for voiced fricatives (z, zh, v, ð).
- Display: drawn filter (teal), source × filter (dashed, for pink/brown), and measured output from an AnalyserNode (fftSize 4096, smoothing 0.85), calibrated to dB relative to the unfiltered source. A 20 ms waveform strip shows live output, or an offline preview when stopped.
- Fricative presets (approximate, written as Hz/dB points): /s/ peak ~4.5–8.5 kHz at 0 dB; /ʃ/ peak ~2.5–3.2 kHz; /f/ and /θ/ flat around −20 dB above 1.5–2 kHz; /h/ shaped like /ɑ/ formants.
- Test: the measured output matched the drawn curve within ~1 dB (s preset and a hand-drawn 2–3 kHz band).

## Ideas for later parts
- Mixing noise into the formant filter (breathy voice, /h/ from the vowel filter), amplitude envelopes for bursts (p, t, k) and transitions, spectrogram, analyzing recorded fricatives and fitting the drawn filter to them.
