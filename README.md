# Padel Coach

A phone-first padel technique coach that runs entirely in the browser.

**Open it:** https://mousawi45.github.io/padel-coach/ (on iPhone: Share → Add to Home Screen for a full-screen app)

## What it does

- **Learn**: 11 strokes (ready position and split step, forehand, backhand, forehand and backhand volleys, lob, bandeja, víbora, smash, serve, back-wall forehand). Each has an animated player on a padel court, phase-by-phase cues, a spoken walkthrough and common mistakes.
- **Live coach**: prop the phone up side-on and play. It tracks your body, recognises each shot (forehand, backhand, volleys, lob, overheads), and after every swing says the one thing to fix. It records the session, so when you stop you can review every swing frame by frame with the skeleton overlay.
- **Analyze a clip**: record or upload a video. Each swing gets checks for knee bend, contact point, contact height, arm shape, shoulder turn and follow-through, with your frame shown next to the model position.
- **Drills**: voice-guided shadow and reaction drills with adjustable sets, reps, tempo and rest.
- **Progress**: scores per stroke over time, stored in this browser.

## Notes

- Video never leaves your phone: pose tracking runs on the device.
- Pose tracking uses Google's [MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) (Apache 2.0), loaded at run time from jsDelivr and Google's model storage.
- Measurements are estimates from a single phone camera. They are most reliable with a side-on view at hip height, 4–6 m away, with your whole body in frame.
- Stroke recognition for volley side (forehand or backhand) and overhead type (bandeja, víbora or smash) is a best guess and will improve with tuning on real clips.
