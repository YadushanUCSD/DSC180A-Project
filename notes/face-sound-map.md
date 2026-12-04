# Face Sound Map (face version of Gesture Blend Map)

Single-file HTML. Open it directly in a browser (Safari, Chrome or Edge); the camera and mic don't work inside the Claude viewer. Built 2026-12-01 from Gesture Blend Map v10 (fricatives). The analysis (pitch, harmonics, LPC formants, 24-band noise, fricative rule, vowels-stay-pure), synthesis (48 harmonic oscillators + 24 band-pass noise filters, exact noise level), microphone/file input and the harmonics chart/waveform are unchanged. Hand tracking, the 2D map, lines, tracing and blending are removed. The face-tracking model downloads the first time, so it needs an internet connection.

## Idea
Each sound you record is learned together with the face you make while recording it. Afterwards, making that face again plays the sound back, rebuilt from its harmonics and noise. A relaxed, resting face is silent.

## How it works
- Tracker: MediaPipe FaceLandmarker (tasks-vision 0.10.14, face_landmarker float16 model), numFaces 1, outputFaceBlendshapes. CPU by default, GPU option with automatic fallback (same watchdog/still-frame fallback as before).
- Face = 41 of MediaPipe's 52 blendshapes (left out: _neutral, eye blinks, eye look directions), each 0–1, smoothed (EMA 0.6).
- Distance = weighted Euclidean: mouth/jaw/cheek movements weight 1, brows/eyes/nose 0.7 ("Whole face") or 0 ("Mouth and jaw" setting).
- **Record:** hold Space (release stops), or tap Space (< 350 ms) to start and tap again to stop; also a Record button. Needs the camera on and a face in view. Face vectors are collected every tracked frame while recording; the face template = mean over the frames inside the analysed (non-silent) part of the sound, minus the first and last 15%. A face picture (88 px, nearest the middle of the sound) is kept as a thumbnail.
- Every recording becomes one held sound: vowel or fricative. Default name from what it sounds like ("ah", "s", "ah 2").
- **Play:** the closest learned face wins if its distance ≤ Match (default 0.35, slider 0.12–0.9) and it is closer than the resting face; a new winner must hold for 2 frames. Match % = 1 − d/(2·Match) (50% at the edge).
- **Resting face:** learned automatically (1 s) the first time the camera sees a face; re-learn with R or the button. Faces closest to it are silent.
- Per sound: ▶ Original, ▶ Synth (1.2 s preview without the face), Re-learn face (1 s), Delete. Warns when a new sound's face is within 0.8 × Match of another sound's face, or close to the resting face.
- Pitch: From recordings (default) / Head distance (outer-eye-corner span, Set far/Set near calibration) / Fixed.
- Keys: Space record, R resting face, M sound on/off.
- Saved in localStorage key face-sound-map-v1; faces stored with the feature names so a changed feature list remaps.

## Tests (headless Chrome, fake mic + fake blendshapes, 2026-12-01)
- Rest face auto-learned; "a" recorded with an open-jaw face → vowel ɑ, 130 Hz, F 753/1080/2442; synthetic hiss with a smile face → fricative, 100% noise.
- Open-jaw face plays "ah" (0% noise), smile face plays the fricative (100% noise), rest face silent; tap-to-start/tap-to-stop works; save + reload keeps sounds and rest face; no JS errors.
- Real camera test (2026-12-03): tested by the author with his own face and webcam; learned sounds play back when their faces are made again.

## Ideas
Blending between neighbouring faces (weighted by face distance) for transitions; per-frame face↔sound matching for recordings that change over time (s → a); per-sound match radius; show which face movements separate two confusable sounds.
