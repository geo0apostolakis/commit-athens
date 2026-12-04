# Face analysis in the browser for "O Takis Xerei"

Research date 2026-12-04. Tags: VERIFIED = checked on official docs or GitHub today. UNVERIFIED = from memory or secondary sources, check before relying on it.

## Bottom line

- Use **MediaPipe Face Landmarker** (`@mediapipe/tasks-vision`). One model gives 478 landmarks, 52 ARKit-style blendshapes (smile, blink, eye look direction) and a 4x4 head transform matrix. It runs in the browser on WebAssembly/GPU, no server, no key. VERIFIED (Google AI Edge docs, updated 2026-12-03).
- Every game meter (smile, blink rate, gaze aversion, nod/shake) can be computed from those three outputs with a few lines of math. No emotion model needed.
- **Hume Expression Measurement** is not a fit for a 3 hour build. It is in limited release since 2026-10-06 (access by request) and the video realtime socket accepts at most 3 frames per second. VERIFIED (dev.hume.ai changelog and video realtime docs).
- **@vladmandic/human** (MIT) is the fallback if you want a ready "emotion" label plus gaze and age. Heavier (TensorFlow.js plus several models). face-api.js is effectively unmaintained; skip it.
- Rork / Expo native: MediaPipe tasks-vision is a web library. Simplest path is running the game as a web page (Expo web or a WebView). Native Expo would need a different package. UNVERIFIED for any specific native package.

## Comparison table

| Option | Signals | Speed | Size | License | Setup | Verdict |
|---|---|---|---|---|---|---|
| MediaPipe Face Landmarker | 478 3D landmarks, 52 blendshapes (eyeBlinkLeft, mouthSmileLeft, eyeLookOutLeft...), 4x4 facial transform matrix (VERIFIED) | Real time on laptop webcam, typically 30+ fps with GPU delegate (UNVERIFIED number) | `face_landmarker.task` about 3.7 MB float16 (UNVERIFIED exact size) | Apache 2.0 (VERIFIED for code samples and library) | npm or CDN, 15 lines | Pick this |
| @vladmandic/human | Face mesh (MediaPipe FaceMesh), iris, emotion (Oarriaga model, 7 classes), age, gender, gaze, gestures like "head nod", body, hands (VERIFIED feature list) | Real time, depends on models enabled (UNVERIFIED) | Several MB across models (UNVERIFIED) | MIT (VERIFIED) | npm, config object | Fallback for emotion label |
| face-api.js (justadudewhohacks) | 68 landmarks, 7 expressions, age, gender | Real time on tiny detector | Small models | MIT | npm | Unmaintained since about 2020; vladmandic/face-api fork exists (UNVERIFIED dates). Skip |
| Hume Expression Measurement | Video: 48 expressions + 27 facial action descriptions (e.g. smile) per face. Audio: 413 to 415 expressions + 190 voice attributes per speech window (VERIFIED) | Video realtime max 3 fps; JPEG per WebSocket frame, 2 MB cap (VERIFIED) | Cloud | Commercial, API key, limited release by request (VERIFIED) | WSS + key; key must not ship in browser | Too slow to get access today |
| Native alternative: ARKit face tracking (iOS) | Same 52 blendshapes natively | 60 fps | Built in | Apple | Needs native module, not in Expo Go | Only if going native |

Note on blendshape sides: `*Left` and `*Right` refer to the subject's face, not the viewer. A mirrored selfie image flips them. VERIFIED (Google docs).

## Signals to meters (formulas)

All blendshape scores are 0 to 1. Smooth everything with an exponential moving average: `ema = ema + 0.3 * (x - ema)`. Thresholds below are starting points to tune live on the demo laptop (UNVERIFIED unless marked).

1. **Smile score (desire)**
   `smile = (mouthSmileLeft + mouthSmileRight) / 2`. Smiling if `ema(smile) > 0.5`. Desire meter = `ema(smile) * 100`. Also useful: `cheekSquint*` rises on a real (Duchenne) smile, so `realSmile = smile * 0.7 + (cheekSquintLeft + cheekSquintRight)/2 * 0.3`.

2. **Blink rate per minute (nerves)**
   `blink = (eyeBlinkLeft + eyeBlinkRight) / 2`. Hysteresis: eye closed when `blink > 0.5`, open again when `blink < 0.3`. Count a blink on each closed to open transition. Keep timestamps in a 60 s sliding window; `bpm = count in last 60 s` (show early value as `count * 60 / elapsedSec`).
   Baseline: resting adults blink about 15 to 20 times per minute, and rate rises with stress and talking (UNVERIFIED, widely cited). Nerves meter = `clamp((bpm - 15) / 20, 0, 1)`. Better: calibrate a personal baseline in the first 10 s.
   Landmark alternative: Eye Aspect Ratio (Soukupova and Cech, 2016), blink when EAR < about 0.2 for 2 to 3 frames (UNVERIFIED threshold from paper memory).

3. **Gaze aversion % (lying)**
   Horizontal: `gazeX = ((eyeLookOutLeft + eyeLookInRight) - (eyeLookInLeft + eyeLookOutRight)) / 2`. Vertical: `gazeY = (eyeLookUpLeft + eyeLookUpRight - eyeLookDownLeft - eyeLookDownRight) / 2`.
   Looking away if `|gazeX| > 0.35 or |gazeY| > 0.35`, OR head yaw beyond 20 degrees (below). `aversion% = frames looking away / frames in last 10 s * 100`.

4. **Head yaw / pitch from the transform matrix**
   `m = result.facialTransformationMatrixes[0].data` (16 numbers, column-major). Approx:
   `yaw = atan2(-m[2], sqrt(m[6]^2 + m[10]^2))`, `pitch = atan2(m[6], m[10])` (in radians, convert x 180/PI). Sign conventions vary; log values and flip as needed (UNVERIFIED indexing, test it).

5. **Nod / shake detection**
   Keep the last 1.5 s of yaw and pitch. Shake (no) = yaw crosses zero-centered band at least 3 times with peak-to-peak > 15 degrees, and pitch peak-to-peak < 8 degrees. Nod (yes) = same on pitch with peak-to-peak > 10 degrees. Simple direction-change counter: count sign changes of the frame-to-frame delta when |delta| > 1 degree.
   Human library also has built-in "head nod / shake" style gestures (UNVERIFIED exact names).

6. **Price move rule (game design, not from sources)**
   `price += base * (0.6*desire + 0.3*nerves + 0.4*aversion - 0.2*poker)` per second, where `poker = 1 - max(desire, nerves)`.

## Code

Minimal browser page. Runs from any static server (camera needs https or localhost).

```html
<video id="v" autoplay playsinline muted style="transform:scaleX(-1)"></video>
<pre id="out"></pre>
<script type="module">
import { FaceLandmarker, FilesetResolver } from
  "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/vision_bundle.mjs";

const fileset = await FilesetResolver.forVisionTasks(
  "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm");
const lm = await FaceLandmarker.createFromOptions(fileset, {
  baseOptions: {
    modelAssetPath: "https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task",
    delegate: "GPU",
  },
  runningMode: "VIDEO",
  numFaces: 1,
  outputFaceBlendshapes: true,
  outputFacialTransformationMatrixes: true,
});

const v = document.getElementById("v");
v.srcObject = await navigator.mediaDevices.getUserMedia({ video: true });
await v.play();

let closed = false, blinks = [], smoothSmile = 0;
function loop() {
  const r = lm.detectForVideo(v, performance.now());
  if (r.faceBlendshapes?.length) {
    const s = Object.fromEntries(r.faceBlendshapes[0].categories.map(c => [c.categoryName, c.score]));
    const smile = (s.mouthSmileLeft + s.mouthSmileRight) / 2;
    smoothSmile += 0.3 * (smile - smoothSmile);
    const blink = (s.eyeBlinkLeft + s.eyeBlinkRight) / 2;
    if (!closed && blink > 0.5) closed = true;
    if (closed && blink < 0.3) { closed = false; blinks.push(Date.now()); }
    blinks = blinks.filter(t => Date.now() - t < 60000);
    const gazeX = ((s.eyeLookOutLeft + s.eyeLookInRight) - (s.eyeLookInLeft + s.eyeLookOutRight)) / 2;
    const m = r.facialTransformationMatrixes[0].data;
    const yaw = Math.atan2(-m[2], Math.hypot(m[6], m[10])) * 180 / Math.PI;
    document.getElementById("out").textContent =
      `smile ${smoothSmile.toFixed(2)}  blinks/min ${blinks.length}  gazeX ${gazeX.toFixed(2)}  yaw ${yaw.toFixed(0)}`;
  }
  requestAnimationFrame(loop);
}
loop();
</script>
```

Pin the package version that is current on npm when you build; 0.10.14 is a known older release (UNVERIFIED that it is the latest). Model URL pattern is the one in Google's samples (UNVERIFIED exact path today, check the docs page if it 404s).

## Gaps and confidence

- Not measured here: actual fps on the demo laptop and phone. Test in the first 15 minutes.
- "Smile = desire, blinks = nerves, looking away = lying" is a game premise, not science. Gaze aversion is a poor lie cue in research. Say so on stage; it fits the "ridiculous" theme.
- Hume would add voice prosody, but access is by request and 3 fps video. ElevenLabs prize is about voice output, so do face locally and spend Hume time on nothing.
- Matrix index formulas for yaw/pitch need a quick live check.
- Overall confidence: high on MediaPipe choice and signal list, medium on numeric thresholds.

## Sources

- Google AI Edge, Face Landmarker guide (updated 2026-12-03): https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker
- Same guide, config options and outputs (updated 2026-11-16): https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker
- vladmandic/human GitHub, MIT license (accessed 2026-12-04): https://github.com/vladmandic/human
- Human docs, default models list (accessed 2026-12-04): https://vladmandic.github.io/human
- Hume Expression Measurement overview (accessed 2026-12-04): https://dev.hume.ai/expression-measurement/docs/overview
- Hume video realtime limits, 3 fps (accessed 2026-12-04): https://dev.hume.ai/expression-measurement/docs/video/realtime
- Hume changelog, limited release (2026-10-06): https://dev.hume.ai/expression-measurement/changelog/2026/10/6
- Soukupova and Cech, "Real-Time Eye Blink Detection using Facial Landmarks" (2016), CVWW (UNVERIFIED link not fetched)
