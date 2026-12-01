# Gesture Blend Map (camera version of Vowel Blend Map)

Single-file HTML. Open it directly in a browser (or serve the folder; see Permissions); the camera and microphone don't work inside the Claude viewer. Built from Vowel Blend Map v3 (same analysis, blending and synthesis code) plus the Hand Theremin's camera tracking (MediaPipe HandLandmarker, tasks-vision 0.10.14 via jsDelivr, numHands 2). The hand-tracking model downloads the first time, so it needs an internet connection.

**Browser status:** works in Safari. In Chrome on one computer, v1 froze as soon as the camera saw movement and v2 never detected the hand, so Chrome there likely has a graphics/WebGL problem. v3 added a still-frame fallback and on-screen tracker errors. Safari doesn't remember camera/microphone permission for pages opened as files, so it asks once per page load; serving from localhost lets Safari remember (see Permissions).

## Controls (v7): hand direction aims, both fists record, distance sets pitch
- **Left hand direction → x.** Straight up = middle; tilted to your left → toward the left edge; tilted to your right → toward the right edge.
- **Right hand direction → y.** Straight up = middle; tilted right → up; tilted left → down ("Reverse up/down" flips this).
- Direction = the line from the wrist to the centre of the four knuckles (landmarks 0 → 5, 9, 13, 17), measured from the player's side so Mirror doesn't change it. 0° = up, ± = toward your right/left; pointing down clamps to ±90°. Works for open hands and fists, so you can steer while recording. Smoothed (EMA 0.5).
- Tilt range setting: ±25–90° reaches the edge (default ±60°). x = 0.5 + tiltL/(2·range), y = 0.5 − tiltR/(2·range), clamped.
- **Both fists closed = record** at the aimed point. Hold your tilt still for a point, keep tilting while sounding for a line. Recording starts only at the moment both fists close; opening either hand (or losing one for 8 frames) stops. One fist alone does nothing.
- **Open hands = listen.** Both hands must be in view to define the point; the blend of the placed sounds there is synthesized.
- **Pitch = hand distance.** Palm size = mean wrist-to-knuckle length / frame height, averaged (log) over the hands in view, smoothed (EMA 0.35). Size between Far (default 0.12) and Near (default 0.32) maps on a log scale to the Low–High notes (default 80–640 Hz). "Set far" / "Set near" buttons store the current size; near is kept ≥ 1.3 × far. Snap to semitones optional. No hands in view → pitch follows recordings.
- Pitch setting: Hand distance (default) / From recordings / Fixed.
- Listen only mode: nothing is recorded.
- The mouse, touch and arrow keys still work as in Vowel Blend Map.

## Permissions
- Start camera asks for camera + microphone in one request (one prompt); the audio track goes to the recorder, the video track to the tracker. If the combined request fails, it falls back to camera only.
- Only one microphone request can be open at a time.
- Hand gestures never request permission; with the mic off, both fists show "The microphone is off… click Turn on microphone". The mouse press and the Turn on microphone button still ask.
- If the mic track ends (system/another app), the app says so and waits for the button instead of re-asking.
- Separate messages for "not allowed" (with the browser's error name) and "allowed but couldn't connect" (with the error), each with Try again.
- To stop Safari asking on every load: in Terminal, `cd` to the file's folder, run `python3 -m http.server 8000`, open http://localhost:8000/ and the app's page, then Safari → Settings for localhost → Camera: Allow, Microphone: Allow.

## Tracking details
- Hand assignment: MediaPipe labels hands as if the image were mirrored; frames here are not mirrored, so its "Left" = the player's right hand. If both get the same label (or none), the hand with the smaller raw-image x is the right hand. "Swap hands" flips everything.
- Fist measure per hand = mean over 4 fingers of (fingertip–wrist) / (knuckle–wrist) distance; ~1.9 open, ~0.8–1.2 fist. Fist below the Fist setting (default 1.32), opens again at +0.18; 3 frames in a row to change.
- A hand gesture needs to span ≥ 0.04 units to become a line (mouse: 0.015).
- Tracking runs on its own timer (≤ 30 times a second); tracker on the processor by default, graphics card optional with automatic fallback; still-frame fallback after 5 failed runs; stall watchdog.

## Interface
- Camera line chips: status (Show both hands / Show your left|right hand too / Listening / Both fists · recording / Both fists · microphone is off), Left ↔ tilt · open|fist, Right ↕ tilt · open|fist, Pitch · Hz · note (or "Distance pitch is off · click to turn on"); speed readout; tracker error line.
- Drawing: left hand blue, right hand amber, red when a fist; an arrow from each wrist along the measured direction; dashed guide lines through the point (vertical blue = left hand, horizontal amber = right hand); purple pitch scale on the right edge with "closer" at the top and "further" at the bottom, C labels and the current note.
- Settings: Pitch, Hand range (Far/Low, Near/High), Distance (Set far, Set near, live size readout), Tilt (range, Reverse up/down), Snap to semitones, Blend, Reach, Loudness, Vibrato, Mirror, Show hands, Swap hands, Video brightness, Fist, Tracker (Processor / Graphics card). Saved in localStorage key gesture-blend-map-v1.

## Version history
- **v1:** one hand: fist records, palm position is the point.
- **v2:** browser shows the video itself; tracker on the processor by default with GPU fallback; tracking on its own ≤ 30/s timer; panels ≤ ~16/s; stall watchdog.
- **v3:** tracker errors shown on screen; still-frame fallback after 5 failed runs.
- **v4:** two hands: left hand records and moves (palm position), right-hand height = pitch.
- **v5:** fix: old saved "From recordings" pitch setting no longer disables the pitch hand; clickable pitch-off chip.
- **v6:** current controls (see above). Fake two-hand tracker test: both up → (0.5, 0.5); left 60° left → x 0; left 30° right → x 0.75; right 30° right → y 0.25 (up); right 60° left → y 1; palm size 0.12 / 0.20 / 0.32 → 82 / 241 / 640 Hz played; one fist → no recording; both fists → point at the aimed spot; sweeping while both fists → 2.5 s line.
- **v7 (this version):** fix: endless microphone prompts. Camera and mic were separate requests, and every both-fists gesture (and every mouse press) re-requested the mic. Start + two fist gestures went from 4 requests to 1; recording still works.

## If Chrome still fails
Read the tracker error line and the grey readout. Check Chrome Settings → System → "Use graphics acceleration when available" (on, then relaunch), try an Incognito window, and look at chrome://gpu for WebGL/WebGL2 marked unavailable.

## Ideas
Hold the last value of a hand that leaves view; vibrato from wrist roll; pinch to delete the nearest sound; pitch glide setting.
