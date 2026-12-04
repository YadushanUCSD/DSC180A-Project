# Gesture Blend Map (camera version of Vowel Blend Map)

Single-file HTML. Open it directly in a browser (or serve the folder; see Permissions); the camera and mic don't work inside the Claude viewer. Built from Vowel Blend Map v3 (same analysis, blending and synthesis code) plus the Hand Theremin's camera tracking (MediaPipe HandLandmarker, tasks-vision 0.10.14 via jsDelivr, numHands 2). The hand-tracking model downloads the first time, so it needs an internet connection. Since v8 it also records, blends and synthesizes fricatives (noise); since v9 vowels stay pure (noise only where a fricative was recorded); since v10 vowel ↔ fricative blends morph through a whispered vowel. **The version in this repo is v10.**

**Browser status:** works in Safari. In Chrome on one computer, v1 froze as soon as the camera saw movement and v2 never detected the hand, so Chrome there likely has a graphics/WebGL problem. v3 added a still-frame fallback and on-screen tracker errors. Safari doesn't remember camera/microphone permission for pages opened as files, so it asks once per page load; serving from localhost lets Safari remember (see Permissions).

## Controls: hand direction aims, both fists record, distance sets pitch
- **Left hand direction → x.** Straight up = middle; tilted to your left → toward the left edge; tilted to your right → toward the right edge.
- **Right hand direction → y.** Straight up = middle; tilted right → up; tilted left → down ("Reverse up/down" flips this).
- Direction = the line from the wrist to the centre of the four knuckles (landmarks 0 → 5, 9, 13, 17), measured from the player's side so Mirror doesn't change it. 0° = up, ± = toward your right/left; pointing down clamps to ±90°. Works for open hands and fists, so you can steer while recording. Smoothed (EMA 0.5).
- Tilt range setting: ±25–90° reaches the edge (default ±60°). x = 0.5 + tiltL/(2·range), y = 0.5 − tiltR/(2·range), clamped.
- **Both fists closed = record** at the aimed point. Hold your tilt still for a point, keep tilting while sounding for a line. Recording starts only at the moment both fists close; opening either hand (or losing one for 8 frames) stops. One fist alone does nothing.
- **Open hands = listen.** Both hands must be in view to define the point; the blend of the placed sounds there is synthesized.
- **Pitch = hand distance.** Palm size = mean wrist-to-knuckle length / frame height, averaged (log) over the hands in view, smoothed (EMA 0.35). Size between Far (default 0.12) and Near (default 0.32) maps on a log scale to the Low–High notes (default 80–640 Hz). "Set far" / "Set near" buttons store the current size; near is kept ≥ 1.3 × far. Snap to semitones optional. No hands in view → pitch follows recordings. Pitch only affects the voiced part, not the noise.
- Pitch setting: Hand distance (default) / From recordings / Fixed.
- Listen only mode: nothing is recorded.
- The mouse, touch and arrow keys still work as in Vowel Blend Map.

## Fricatives (v8–v10)
### Analysis
- Every recording is resampled twice: 11 025 Hz (pitch, harmonics, LPC formants, as before) and 22 050 Hz (loudness and noise; an "s" hiss sits at ~5–9 kHz, above the 5.5 kHz the vowel analysis sees).
- Silence trimming uses full-band (22 kHz) loudness, not voicing, so unvoiced sounds are kept: a frame is active if ≥ 5% of the loudest frame's RMS (−26 dB) and above min(2.5 × the quietest 5% of frames, 25% of max) and 0.002. Needs ≥ 6 active frames.
- Pitch (YIN, strict) only on frames with enough 11 kHz energy; voiced runs shorter than 3 frames are dropped (stray pitch in noise).
- Per frame (every 23 ms): 2048-point Hann spectrum at 22 050 Hz (10.8 Hz bins). Noise spectrum = 24 log-spaced bands, 200 Hz–10 kHz (0.235 octave apart). Unvoiced frame: band mean power (3 neighbouring spectra averaged), all of the frame counts as noise. Voiced frame: only bins more than max(0.25·f0, 2.2 bins) from a harmonic; lower quartile × 3.5 (quartile → mean for noise power), capped at the band mean.
- Stored per frame: vdb (voiced level) and ndb (noise level), split from the frame's full-band level by the noise fraction; nz (band shape, dB rel. max, floor −60, smoothed over 3 frames); nzc (noise centre, power-weighted mean log2 frequency); v (voiced or not).
- Labels: noise share < 35% → vowel (nearest standard vowel), unless share ≥ 10% with the noise centre ≥ 2 kHz (voiced fricative). Fricative class from the noise peak above 1 kHz: flat (peak < 7 dB above the 1–10 kHz mean) → f; peak ≥ 4.5 kHz → s; ≥ 1.8 kHz → sh (ʃ); else h. Voiced if noise share < 85% → z, ʒ (zh), v, ɦ.
### Vowels stay pure (v9)
- Problem: recorded vowels played with hiss. A real vowel always measures some "noise" (breath, room/mic hiss, vibrato and jitter smearing the harmonics), and even ~5% is heard as hiss.
- Rule: noise is kept only in fricative moments: noise centre ≥ 2.5 kHz AND (unvoiced, or voiced with noise share ≥ 20%), decided by majority over 5 frames (≈ 0.1 s). Every other moment becomes pure voice at its full level. A recording with no voiced frames at all is kept as recorded (a deliberate noise sound).
- In a voiced recording, quiet unvoiced non-fricative frames at either end (breathy onset/offset) are trimmed like silence.
- Tests: realistic "a", "i", "u" → 0% noise in all frames (v8: 5–6%); breathy "h"+"a" → onset trimmed, 0% noise; "s", "sh", "f" still 100% noise, "z" 24%; "s"→"a" line keeps hiss only in the "s" part.
- Trade-off: breathy "h" and weak low hiss inside a voiced recording are now treated as voice/silence; quiet voiced fricatives need ≥ 20% noise share to keep their hiss.
### Blending
- Each sound brings a voiced part and a noise part. The voiced shape and pitch come from the sounds weighted by w × their voiced amplitude; the noise shape from the sounds with hiss, weighted by w × their noise amplitude.
- Fricative ↔ fricative, Formants mode: each band shape is slid along the log-frequency axis to the blended noise centre, then averaged in dB, so a hiss moves in frequency (s → sh slides down). Harmonic levels mode: band levels averaged in dB.
- **Vowel ↔ fricative (v10): Morph (whisper, default) / Crossfade.**
  - Crossfade: the hiss keeps the fricative's shape and only its loudness changes.
  - Morph: u = the vowels' share of the pull, 0 at the fricative, 1 at the vowel. Hiss stays full until halfway, then fades; the vowel's voice is silent for the first quarter, then comes in; the hiss shape turns into a whispered version of the vowel by halfway. Path: "s" → whispered "a" → breathy "a" → "a".
  - Whisper shape = the vowels' blended formant set as an envelope at the 24 band centres, × lip radiation (+6 dB/octave up to 6 kHz).
  - Test (synthetic "a" at x 0.2 and "s" at 0.8, Reach 1.5): x 0.4 → 91% voice / 9% hiss; 0.5 → 43/57, breathy ɑ; 0.6 → 0/100, whispered ɑ; 0.7 → s-like (centre 5.9 kHz); 0.8 → s.
### Synthesis
- 2 s of Gaussian white noise, looped, through 24 band-pass biquads (Q 4) at the band centres, one gain per band, into the same master/limiter as the 48 harmonic oscillators. Gains ramp in ~30 ms.
- Level is exact: neighbouring filters overlap, so the output power is gᵀ·NX·g/(fs/2), where NX[b][c] = ∫ Re(H_b·conj H_c) df is computed once from the filters' own frequency responses. Measured RMS: 0.120 at every spot (target 0.120), for vowel, hiss and blends.
### Interface
- Chart: "Harmonics and noise being played", 0–10 kHz: harmonic bars plus the noise as a shaded area (power per quarter-octave band), on one dB scale.
- Waveform: voiced part only; "Noise only: no repeating waveform" for pure fricatives.
- Readouts: vowel / fricative / whispered or breathy vowel labels, noise %, noise centre (kHz), whisper %.
- Settings: Noise (off = voiced part only); Vowel ↔ fricative (Morph / Crossfade).

## Permissions
- Start camera asks for camera + microphone in one request (one prompt). If the combined request fails, it falls back to camera only.
- Only one microphone request can be open at a time. Hand gestures never request permission.
- To stop Safari asking on every load: in Terminal, `cd` to the folder, run `python3 -m http.server 8000`, open the app from http://localhost:8000/, then Safari → Settings for localhost → Camera: Allow, Microphone: Allow.

## Tracking details
- Hand assignment: MediaPipe labels hands as if the image were mirrored; frames here are not mirrored, so its "Left" = the player's right hand. If both get the same label (or none), the hand with the smaller raw-image x is the right hand. "Swap hands" flips everything.
- Fist measure per hand = mean over 4 fingers of (fingertip–wrist) / (knuckle–wrist) distance; ~1.9 open, ~0.8–1.2 fist. Fist below the Fist setting (default 1.32), opens again at +0.18; 3 frames in a row to change.
- A hand gesture needs to span ≥ 0.04 units to become a line (mouse: 0.015).
- Reach matters for blends: at the default (3) a sound's pull falls off fast, so most of a blend happens near the midpoint; toward Wide (1.5) the change spreads across the whole gap.

## Version history
- **v1:** one hand: fist records, palm position is the point.
- **v2:** browser shows the video itself; tracker on the processor by default with GPU fallback; tracking on its own ≤ 30/s timer; stall watchdog.
- **v3:** tracker errors shown on screen; still-frame fallback after 5 failed runs.
- **v4:** two hands: left hand records and moves (palm position), right-hand height = pitch.
- **v5:** fix: old saved "From recordings" pitch setting no longer disables the pitch hand.
- **v6:** hand direction aims (left → x, right → y), both fists record, hand distance = pitch.
- **v7:** fix: endless microphone prompts (4 requests → 1).
- **v8:** fricatives: noise analysis, noise synthesis, voice/noise blending.
- **v9:** fix: vowels played with hiss; noise now kept only in fricative moments.
- **v10 (this version):** vowel ↔ fricative Morph through a whispered vowel, with a Crossfade option.

## If Chrome still fails
Read the tracker error line and the grey readout. Check Chrome Settings → System → "Use graphics acceleration when available" (on, then relaunch), try an Incognito window, and look at chrome://gpu for WebGL/WebGL2 marked unavailable.

## Ideas
Stops and plosives (p, t, k: short bursts); a sensitivity setting for the fricative rule; adjustable morph stages; a second control for the noise level; hold the last value of a hand that leaves view; pinch to delete the nearest sound.
