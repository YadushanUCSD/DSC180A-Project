# Vowel Blend Map

Video walkthrough: https://youtu.be/1HsPPfcJtGA (recorded with the earlier v1 preset-vowel version; see History)

Single-file HTML, canvas, Web Audio, no libraries.

## Version 3 (2026-11-15): open space, points and lines drawn while recording
- The space is empty (4:3, coordinates x 0–1, y 0–0.75). Nothing is placed automatically.
- Record mode: press and hold while making a sound → a **point** at that spot. Press and drag while making a sound → a **line**; each spot on the line is timestamped, so the start of the line holds the start of the recording and the end holds the end. Recording stops on release (max 12 s).
- Only sound that was heard counts: leading/trailing silence is trimmed and the gesture is cropped to that time span; if no steady voiced sound is found, nothing is placed. If the cropped gesture spans < 0.015 units it becomes a point.
- While recording, the stroke is drawn solid red where sound is heard and dashed grey where it is silent; a ring shows the live level.
- Listen: hovering anywhere synthesizes the blend of all placed sounds (mouse); Listen mode lets you press-drag to listen (touch). Arrow keys move the listening point.
- Blend weights: inverse-distance, w = 1/(d² + ε²)^(reach/2), reach 1.5–6 (default 3). For a line, d is the distance to the nearest spot on the polyline, and the line contributes the analysis frame at that spot's recording time (interpolating between the two neighbouring frames). Halfway between two points = exactly 50/50.
- Blended per spot: pitch (log average, "From recordings"; or a fixed pitch), loudness (dB average, relative to the loudest frame placed; can be turned off), and timbre (Formants or Harmonic levels mode).
- Placed sounds list: rename, ▶ Original (the recording), ▶ Trace (moves the cursor along a line at the drawn speed, so you hear the line rebuilt from harmonics), Delete, plus Undo and Clear all. Line thickness shows loudness; an arrowhead marks the end.
- Sources: Microphone (works when the HTML file is opened directly in a browser) or Audio file (pressing plays the file from the start; whatever plays while you hold/drag becomes the point/line).
- Saved in localStorage (key vowel-blend-map-v3): elements, analysis frames, audio at 11 kHz.

## Analysis
- Points (held sounds): steadiest loud stretch → YIN f0, harmonic levels (averaged 2048-pt spectra), LPC formants (order 12 at 11025 Hz, Durand–Kerner roots).
- Lines (changing sounds): one frame every 256 samples (23 ms) at 11025 Hz. Voiced = RMS > 10% of max and YIN finds a pitch; f0 and F1–F3 median-smoothed over 5 voiced frames; harmonic levels from 1024-pt spectra summed over 3 neighbouring frames; per-frame loudness in dB; quiet gaps in the middle copy the nearest voiced frame.
- Test (synthetic ah→ee glide, 110→160 Hz, 0.5 s silence each side): trimmed to 0.51–2.51 s; F1 719→300, F2 1107→2260 Hz, f0 111→159 Hz.

## Synthesis
One sine oscillator per harmonic (max 48, ≤ 5 kHz), frequencies and gains ramped ~20 ms, optional vibrato, compressor as a limiter. The synth is muted while recording so it does not feed back into the mic.

## History
- v1: preset vowels (Peterson & Barney) on a regular polygon, Wachspress weights. This is the version in the video and in this repo's history before 2026-11-30.
- v2: recorded vowels at polygon corners, user-set count 2–12.
- v3: open space with freely placed points and time-mapped lines (this version).
- The camera-controlled version is [Gesture Blend Map](gesture-blend-map.md).

## Ideas
Consonant/noise components; let a line be re-recorded in place; export a traced path as audio.
