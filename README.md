# Exercise form simulator

An interactive side-view simulator of eight strength exercises: squat, deadlift, bench press, overhead press, bent-over row, push-up, pull-up and biceps curl.

It shows which muscles work through each rep, the estimated load on each joint, form cues for every phase, and how common mistakes change the position and the joint loads.

## Rep grader

`analyze.html` grades reps from an uploaded side-view video. A pose-tracking model (MediaPipe Pose Landmarker, Apache-2.0, vendored under `vendor/mediapipe/`) finds the joints in each frame in the browser; the video is never uploaded. Fixed rules then count reps and score each one. Scores are only as good as the tracking.

## Run it

It is a single static page with no build step. Serve the folder (the rep grader needs a server to load its model):

```bash
npx serve .
```

## Limits of the model

Joint loads are static estimates for an 80 kg, 1.75 m lifter, from standard body-segment weights and the load's moment arm. They ignore acceleration and individual build. Muscle shading is an approximation scaled from those loads. This is a teaching model and not medical advice.
