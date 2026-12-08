# Trapstyle Sound Studio

A browser-based multitrack recording and mixing studio.

## Run locally
Open `index.html` in a modern browser, preferably from a local web server (microphone recording requires HTTPS or localhost). Allow microphone access when prompted.

## Features
- Record microphone takes with the MediaRecorder API.
- Import audio clips and arrange multiple tracks.
- Playback with per-track volume, pan, mute and solo.
- Per-track low/high shelving EQ and echo (reverb is planned but not yet implemented).
- Master compressor, gain and peak ceiling.
- Render and export a stereo 48 kHz, 16-bit WAV master.
- Save and reopen sessions as JSON project files.

## Notes
Audio processing runs in the browser. Reverb control is reserved in the interface for a future convolution reverb implementation; the current signal chain includes EQ and echo. Playback scheduling has been corrected for clips that begin later on the timeline. Netlify is configured to publish this folder as a static site. This is an initial studio build, not a replacement for professional reference monitoring or a dedicated mastering engineer.