# Handoff: rebuild the simulator around a 3D rigged figure

This note is for a new session picking the work up on a local machine. It covers what exists, how it works, and the plan for the next step.

## Where things stand

- `index.html` is the whole app: one static page, no build step, no dependencies except Google Fonts. Canvas 2D drawing, inline CSS and JS.
- Live at https://exercise-form-sim.vercel.app. The Vercel project `exercise-form-sim` (team `bobby-6264s-projects`) is linked to this repo; pushes to `main` deploy to production. Framework preset is "Other", no build command.
- It simulates eight lifts from the side: squat, deadlift, bench press, overhead press, bent-over row, push-up, pull-up, biceps curl.
- The owner has seen it, said it looks good, and asked for a more realistic lifter. The agreed direction is a 3D rigged **female** figure.

## Rep grader (added after the simulator)

`analyze.html` is a second, separate page: upload a side-view video, MediaPipe Pose Landmarker (vendored in `vendor/mediapipe/`, about 28 MB) tracks the joints in the browser, and rule-based checks in the `LIFTS` table count reps and score each one. It opens on built-in demo data. It has been tested with the demo data and with a clip containing no person; it has **not** been tested on a real lifting video, so thresholds in `LIFTS` are untuned. `index.html` only links to it, so the 3D rebuild can leave it alone, but keep that link.

## The task

Replace the 2D capsule figure with a 3D rigged female model that the viewer can orbit, keeping everything the current page does.

### Model (agreed with the owner)

- **Quaternius Universal Base Characters**, the **regular-proportion female**. Licence is CC0 (commercial use allowed, no credit required). About 13k triangles, humanoid rig, ships as glTF.
- Download the free Standard package from https://quaternius.com/packs/universalbasecharacters.html (also at https://quaternius.itch.io/universal-base-characters). Nobody has downloaded or inspected it yet: the previous session's network blocked the host. Check the licence file in the package before committing the model.
- Commit only the one character's files (`.glb`, or `.gltf` + `.bin` + textures) under `assets/`, not the whole pack. Add a line to the README crediting the source and licence.
- The "superhero" female is the fallback if the owner wants a more athletic build. Do not switch to a male figure.
- Alternatives that were considered and set aside: MakeHuman/MPFB (more realistic, but needs a Blender export and the CC0 condition for the plugin route was unclear), Z-Anatomy (separate muscles, but no female version and CC BY-SA), marketplace "free" models (custom licences, some forbid redistribution).

### Approach

1. Load the model with three.js and GLTFLoader from a pinned CDN version, with OrbitControls. Offer preset views: side, front, top.
2. Inspect the rig first: bone names, rest pose (T or A pose), and segment lengths. Everything after this depends on it.
3. Drive the bones from the existing kinematics. The current code computes joint positions per frame; convert each segment (thigh, shank, trunk, upper arm, forearm) into a bone rotation that aims the bone from its proximal joint to its distal joint. Mirror the limbs to the far side.
4. Either scale the model to the sim's segment lengths, or better, read the segment lengths from the model and feed them into `L` so the maths and the mesh agree.
5. Muscles: the model is a single skin, so there are no separate muscle meshes. Paint muscle regions onto the surface (vertex colours or a region mask keyed by bone weights and position) and tint them with the existing `heat()` scale.
6. Port the overlays to 3D: joint load rings (billboarded), the load line, moment-arm markers, bar path, balance point, the barbell, bench and pull-up bar.
7. Keep the side panel, controls, phases, faults and readouts as they are.

### What 3D should add

The current sim cannot show faults that are only visible from the front. Once the figure is 3D, add at least: knees caving in on the squat, and visible elbow flare on bench press and push-up (flare is already calculated, just not visible from the side).

## How the current code works

All in the `<script>` at the bottom of `index.html`.

- **Constants.** `L` holds segment lengths in metres and `MS` holds segment mass fractions for a fixed 80 kg, 1.75 m lifter. Coordinates are metres, x forward, y up, z sideways from the midline; the floor is y = 0.
- **Exercises.** `EX` has one entry per lift: text (cues, checklist, faults), the camera `view` box, how it is supported, which muscles it uses, and a `pose(t, fault)` function. `t` runs 0 to 1 from the start position to the end of the first moving phase. `pose` returns joint positions (`ankle`, `knee`, `hip`, `sh`, `elbow`, `hand`, optionally `toe`, `heel`, `bar`) and a `bow` value for spine rounding or arching. Legs and trunk are solved in 2D with `ik2`; arms in 3D with `ik3` and a pole vector.
- **`finish(p)`** fills in the spine curve (a quadratic through hip, a mid point and shoulder), the head, the feet and the lower-back point.
- **`physics(p, ex, loadKg)`** builds a list of downward forces (segment weights, the load, and support reactions for push-up and pull-up) tagged by position along the chain hand → forearm → upper arm → thorax → pelvis → thigh → shank → foot. Each joint's moment is the sum of force × horizontal distance for everything on one side of it. Shoulder and elbow use 3D distance and are per arm; hip, knee and ankle are per side; lower back is the total.
- **`analyse()`** samples the rep to get each joint's peak load with correct form and with the selected fault. Those peaks scale the bars and normalise muscle activation.
- **`activations()`** gives each muscle a level from its hand-set peak, its role, the current load on its driver joint, the phase and the weight on the bar.
- **Timeline.** `S.s` runs 0 to 1 over a rep in four phases with durations `SEG = [.4, .1, .4, .1]`: move, hold, return, hold. `depth(s)` converts that to `t`.
- **Drawing.** `draw()` renders the floor, props, body segments, muscle shapes (`musclePolys`), bar, mechanics overlays and joint rings on the canvas. This is the part the 3D rebuild replaces.
- **Faults.** Each fault changes the pose inside `pose()` and may carry a `risk` map that flags a joint red with a short reason.

## Known limits (keep these stated on the page)

- Joint loads are static estimates. They ignore acceleration and individual build.
- Muscle levels are approximations set by hand from general EMG knowledge, not taken from a cited dataset.
- The lifter's size is fixed. Height, weight and limb-length controls were discussed as a possible later addition, not requested yet.
- Poses are calculated from geometry, not motion capture, so the movement is a little mechanical. Reference video or mocap of each lift would improve it.

## Open items

- The page was checked in still frames for all eight lifts before the last small fixes (joint label de-overlap, layout); it was not re-screenshotted after them.
- Automatic redeploy on push has not been tested with a second push. If a push does not deploy, check that Vercel's GitHub integration has access to this repo.
- The owner has not asked for a pull request workflow; work so far has gone straight to `main`.

## Checking your work

Serve the folder (`npx serve .`) and step through every lift at the start, middle and end of the rep, with each fault on and off. Confirm there are no console errors, the figure's hands stay on the bar, the feet stay on the floor, and the joint load numbers match the current live site for the same lift, weight and position.
