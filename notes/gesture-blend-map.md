# Gesture Blend Map (camera version of Vowel Blend Map)

Single-file HTML. Open it directly in a browser (or serve the folder with `python3 -m http.server 8000`); the camera and microphone need browser permission. Built from Vowel Blend Map v3 (same analysis, blending and synthesis code) plus the Hand Theremin's camera tracking (MediaPipe HandLandmarker, tasks-vision 0.10.14 via jsDelivr, numHands 2). The hand-tracking model downloads the first time, so it needs an internet connection.

## Controls (the version in this repo)
### Left hand — place sounds and listen
- **Fist = record.** Close your fist and make a sound. Keep the fist still for a **point**, or move it while sounding to draw a **line** that follows the recording in time. Open your hand to stop (or lose the hand for 8 frames).
- **Open hand = listen.** The palm centre (wrist + four knuckles, smoothed) is the listening point; the blend of the placed sounds there is synthesized.
- A hand gesture needs to span ≥ 0.04 units to become a line (mouse: 0.015), because a hand on camera jitters more than a mouse.
### Right hand — pitch
- Height sets the pitch: 10% from the top of the view = High note, 10% from the bottom = Low note, on a log scale (default 80–640 Hz; Low range 40–400 Hz, High range 150–1500 Hz, High kept ≥ 1.5 × Low). Snap to semitones optional.
- A pitch scale on the right edge of the view shows where each C sits and the current note.
- With the right hand out of view, the pitch follows the recordings. Pitch setting: Right hand (default) / From recordings / Fixed.
### Other input
- Mouse, touch and arrow keys work as in Vowel Blend Map. Listen only mode records nothing.
- Source: microphone (turns on with the camera) or an audio file (closing the fist plays it from the start; whatever plays while the fist is closed becomes the point or line).

## Tracking details
- Hand assignment: MediaPipe labels hands as if the image were mirrored; frames here are not mirrored, so its "Left" = the player's right hand. If both get the same label, the hand on the raw image's left is the right hand. "Swap hands" flips everything.
- Fist measure per hand = mean over 4 fingers of (fingertip–wrist) / (knuckle–wrist) distance; ~1.9 open, ~0.9–1.2 fist. Fist below the Fist setting (default 1.32), opens again at +0.18; 3 frames in a row to change.
- Tracking runs on its own timer (≤ 30 times a second), separate from drawing; side panels redraw ≤ ~16 times a second.
- Tracker on the processor (CPU) by default, graphics card (GPU) optional; falls back to the processor if the GPU is too slow. After 5 failed tracker runs it switches to still frames copied from the video. A watchdog restarts the camera image if it stalls.

## Interface
- Camera status line: left-hand chip (not in view / open · listening / fist · recording), open↔fist meter, right-hand pitch chip, tracking speed readout, tracker error line.
- Hands drawn on the video (left hand red when a fist), the recorded gesture drawn live (solid red where sound is heard, dashed grey where silent).
- Settings: Pitch, Hand range, Snap to semitones, Blend (Formants / Harmonic levels), Reach, Loudness, Vibrato, Mirror, Show hands, Swap hands, Video brightness, Fist, Tracker. Saved in localStorage (key gesture-blend-map-v1).

## Version history
- **v1:** one hand: fist records, palm position is the point.
- **v2:** browser shows the video itself; tracker on the processor by default with GPU fallback; tracking on its own timer; stall watchdog.
- **v3:** tracker errors shown on screen; still-frame fallback after 5 failed runs.
- **v4:** two hands: left hand records and moves (palm position), right-hand height = pitch.
- **v5:** fix: an old saved "From recordings" pitch setting no longer disables the pitch hand; clickable pitch-off chip. **← the version in this repo**
- **v6–v7 (later, not yet in this repo):** hand tilt aims the point (left = x, right = y), both fists record, hand distance from the camera sets the pitch; camera and microphone requested together in one prompt.

## Browser notes
Works in Safari. On one Chrome setup the tracker froze or never detected a hand, likely a graphics/WebGL problem: check Chrome Settings → System → "Use graphics acceleration when available", try an Incognito window, and look at chrome://gpu. Safari asks for camera/microphone on every load for pages opened as files; serving from localhost lets it remember.
