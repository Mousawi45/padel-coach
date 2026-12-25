# Padel Coach

A phone-first padel coach that runs entirely in the browser: technique, matches and practice in one app.

**Open it:** https://mousawi45.github.io/padel-coach/ (on iPhone: Share → Add to Home Screen; on Android: menu → Add to Home screen)

## Tabs

- **Learn**: 11 strokes (ready position and split step, forehand, backhand, forehand and backhand volleys, lob, bandeja, víbora, smash, serve, back-wall forehand). Each has an animated player on a padel court, phase-by-phase cues, a spoken walkthrough and common mistakes.
- **Coach**: live coaching with the camera (it recognizes each shot and says one fix after every swing, and records the session for review), or record or upload a clip for a swing-by-swing breakdown. Swings are timed from every frame at up to 60 fps.
- **Match**: film a match from high behind the back glass. It tracks all four players on a top-down court: time at the net, in no-man's-land and at the back, heatmaps, distance, pair positioning, points, and your stance (knee bend, racket height) while you are on the near side. Tag how each point ended and which shot it was to see your errors by shot.
- **Drills**: voice-guided shadow and reaction drills with adjustable sets, reps, tempo and rest.
- **Progress**: your focus (the stroke costing you the most, with a lesson, a drill, live coaching and a retest after the next match), match trends and technique scores. Back up and restore everything as one file.

## How to film

- **Technique (Coach):** side-on, phone at hip height, 4–6 m away, whole body in frame. 60 fps, or 120 for overheads.
- **Matches (Match):** high on the mesh above the back glass, centered, landscape, 1080p at 60 fps, stabilization off, "High efficiency video" off.
- Long-press the preview to lock focus and exposure. Saudi power is 60 Hz, so stay on 30, 60 or 120 fps to avoid floodlight flicker.

## Privacy

Video never leaves the phone. Everything is analyzed on the device and saved in the browser's storage on that phone.

## Credits and licenses

- App code: AGPL-3.0 (see LICENSE).
- Player detector in the Match tab: [Ultralytics YOLOv8n](https://github.com/ultralytics/ultralytics), AGPL-3.0, converted to TensorFlow.js (`model/`).
- Pose tracking: Google [MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker), Apache 2.0, loaded at run time from jsDelivr and Google's model storage.
- Detection runtime: [TensorFlow.js](https://github.com/tensorflow/tfjs), Apache 2.0, loaded from jsDelivr.

Measurements are estimates from a single phone camera.
