# Vowel Blend Map — draw with your voice

Video walkthrough: https://youtu.be/1HsPPfcJtGA (recorded with the earlier preset-vowel version; see History)

Single-file HTML, canvas, Web Audio, no libraries.

## Idea
An open space you fill with your own sounds instead of fixed vowels at the corners of a shape. Record a sound to drop a point, or drag while recording to draw a line that follows the recording in time. Then hover anywhere: the harmonics are rebuilt from the points and lines around the cursor.

## Recording
- Record mode: press and hold while making a sound to place a point; drag while making a sound to draw a line.
- Sources: microphone (echo cancellation, noise suppression and auto-gain off) or an audio file.
- Undo, Clear all, and a list of placed sounds with ▶ Original (plays the recording) and ▶ Trace (moves the cursor along a line at the speed it was drawn, so you hear the line rebuilt from harmonics).
- Points and lines are saved in the browser (localStorage).

## Analysis of each recording
- Pitch: YIN.
- Harmonic levels: measured at multiples of f0.
- Formants: linear prediction (LPC, order 12 at 11 kHz, pre-emphasis 0.97, Hamming windows) with polynomial roots.
- Lines are analyzed frame by frame, so every spot on a line maps to a moment in the recording.

## Blending
- Each point or line pulls on the sound with weight 1 / (d² + ε)^(reach/2), where d is the distance from the cursor to the point or to the closest spot on the line; weights are normalized to sum to 1. Halfway between two points is an exact 50/50 mix.
- Reach (Wide / Local) sets how quickly a sound's pull fades with distance.
- Blend "Formants": F1–F3 measured in each recording are slid smoothly between sounds, so in-between spots are real in-between vowels.
- Blend "Harmonic levels": each recording's measured harmonic levels averaged in dB; keeps more of the voice's character.
- Pitch: from the recordings, or fixed. Loudness can follow the recordings. Optional gentle vibrato.

## Readouts
Closest vowel, harmonics being played, waveform.

## History
- v1–v2 (Nov 2): vowels from Peterson & Barney averages at the corners of a regular polygon (3–6 vowels), Wachspress coordinates for the blend, formants interpolated in log frequency. This is the version in the video; it is in this repo's git history before Nov 30.
- v3 (Nov 16): open space filled with the user's own recordings (this version).
- The camera-controlled version is Gesture Blend Map.
