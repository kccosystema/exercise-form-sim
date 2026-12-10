# Exercise form simulator

An interactive side-view simulator of eight strength exercises: squat, deadlift, bench press, overhead press, bent-over row, push-up, pull-up and biceps curl.

It shows which muscles work through each rep, the estimated load on each joint, form cues for every phase, and how common mistakes change the position and the joint loads.

## Run it

It is a single static page with no build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Limits of the model

Joint loads are static estimates for an 80 kg, 1.75 m lifter, from standard body-segment weights and the load's moment arm. They ignore acceleration and individual build. Muscle shading is an approximation scaled from those loads. This is a teaching model and not medical advice.
