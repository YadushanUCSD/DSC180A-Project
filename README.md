AI Use Statement:
As instructed by my project mentor, all code in this repo is vibe coded using Claude. The vibe coded project done in Claude were then pushed to this Repo by Claude. Claude also implemented the videos in this file as well as the hyperlinks to the other parts of this repo. Brief descriptions of the applications and  notes were done by Claude during the pushing process. All videos made explaining the applications and writing of the report document was done by me. 

# DSC180A Project — Agentic Sound Learning

The long-term goal of this project is an application that lets people who cannot speak produce speech with their bodies: specific motions are mapped to specific speech sounds, and performing them in succession produces speech entirely digitally.

This quarter focused on learning the acoustics of sound and speech — sine waves, fundamental frequency and harmonics, the Fourier transform, and the source–filter model of the voice — by building a browser-based tool for each idea. Each app is a single self-contained HTML file (canvas + Web Audio, no build step); open it in Chrome or Edge. Most have a short video walkthrough below.

## Wave Mixer
Type in frequencies and amplitudes to see each sine wave and their sum, hear the combined sound, and find how often the combined wave repeats.

[![Wave Mixer walkthrough](https://img.youtube.com/vi/j-HT9900lNc/hqdefault.jpg)](https://youtu.be/j-HT9900lNc)

[Open the app](apps/wave-mixer/index.html) · [Notes](notes/wave-mixer.md) · [Watch on YouTube](https://youtu.be/j-HT9900lNc)

## Harmonic Lab
Build a tone from a fundamental and its harmonics and watch its waveform and Fourier transform update live. Sing a vowel into the microphone to measure its pitch, harmonics and formants, then recreate it from its harmonics or with a fitted formant filter. A noise panel makes fricatives such as "s", "sh" and "f" by drawing a filter on hiss.

[![Harmonic Lab walkthrough](https://img.youtube.com/vi/ysGRJu2imYo/hqdefault.jpg)](https://youtu.be/ysGRJu2imYo)

[Open the app](apps/harmonic-lab/index.html) · [Notes](notes/harmonic-lab.md) · [Watch on YouTube](https://youtu.be/ysGRJu2imYo)

## Vowel Blend Map
Record your own sounds into an open space: hold to drop a point, drag while recording to draw a line. Hover anywhere to hear harmonics rebuilt from the nearby recordings. *(The video shows the earlier version, where preset vowels sat at the corners of a shape.)*

[![Vowel Blend Map walkthrough](https://img.youtube.com/vi/1HsPPfcJtGA/hqdefault.jpg)](https://youtu.be/1HsPPfcJtGA)

[Open the app](apps/vowel-blend-map/index.html) · [Notes](notes/vowel-blend-map.md) · [Watch on YouTube](https://youtu.be/1HsPPfcJtGA)

## Hand Theremin
A webcam tracks both hands: the right hand's pointing direction sets the pitch and its raised fingers set the loudness, while each finger raised on the left hand adds a harmonic.

[![Hand Theremin walkthrough](https://img.youtube.com/vi/4UiIoKLFAgw/hqdefault.jpg)](https://youtu.be/4UiIoKLFAgw)

[Open the app](apps/hand-theremin/index.html) · [Notes](notes/hand-theremin.md) · [Watch on YouTube](https://youtu.be/4UiIoKLFAgw)

## Gesture Blend Map
The camera version of Vowel Blend Map. Tilt your left hand to aim left/right and your right hand to aim up/down; close both fists while making a sound to record it at that spot (hold still for a point, keep tilting for a line). Open hands play the blend at the point, and moving your hands closer to the camera raises the pitch. Sounds can be vowels or fricatives (s, sh, f, z, v), and blends between a vowel and a fricative pass through a whispered vowel.

[Open the app](apps/gesture-blend-map/index.html) · [Notes](notes/gesture-blend-map.md)

## Face Sound Map
Each sound you record is learned together with the face you make while recording it (hold Space, make a vowel or a fricative, and hold a face). Making that face again plays the sound back, rebuilt from its harmonics and noise; a relaxed, resting face is silent. Face movements are tracked by webcam.

[Open the app](apps/face-sound-map/index.html) · [Notes](notes/face-sound-map.md)

## Running locally
Download or clone the repo, then double-click an app's `index.html`, or serve the folder so the microphone and camera work reliably:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/apps/harmonic-lab/ (or apps/hand-theremin/, etc.)
```

Microphone (Harmonic Lab, Vowel Blend Map, Gesture Blend Map, Face Sound Map) and camera (Hand Theremin, Gesture Blend Map, Face Sound Map) need a browser permission prompt; they work from `localhost` or `file://` in Chrome, Edge or Safari. Hand and face tracking download their models the first time, so it needs an internet connection.

## Background
Vowel formant values are the Peterson & Barney (1952) adult averages.
