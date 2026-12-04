# Face expression, blink and gaze in Expo / React Native

Researched 2026-12-04 for a 3-hour hackathon build.

## Bottom line

- Nothing native that reads faces runs in Expo Go. Every ML Kit or Vision option needs a dev build (prebuild or EAS). VERIFIED for expo-face-detector (Expo docs) and @react-native-ml-kit (its own linking error says "not using Expo managed workflow").
- Fastest real-time native path: `react-native-vision-camera` + `react-native-vision-camera-face-detector`. It returns ML Kit's smilingProbability, left/right eye-open probability and yaw/pitch/roll per frame. VERIFIED (npm README, GitHub releases).
- Fastest path that skips native builds entirely: run MediaPipe Face Landmarker (JS/WASM) in the browser, either as a web build of the Expo app or inside a `react-native-webview`. Its 52 blendshapes include eyeBlinkLeft/Right, mouthSmileLeft/Right and eyeLookOut/In, plus a head transform matrix. Works on any phone browser with camera permission. UNVERIFIED in this session (known from Google AI Edge docs, check the version on CDN).
- Recommendation for a 2-hour build, especially if Rork is in the loop: go web-first with MediaPipe. Keep the vision-camera plugin as the native upgrade only if someone already has Xcode/EAS working.

## Comparison table

| Option | Package | Signals | Real-time fps | Expo Go? | Platforms | Setup effort | Status |
|---|---|---|---|---|---|---|---|
| Vision Camera face plugin | `react-native-vision-camera` + `react-native-vision-camera-face-detector` (v2.1.0, Sep 2026) | bounds, smilingProbability, left/rightEyeOpenProbability, yawAngle/pitchAngle/rollAngle, landmarks, contours, tracking ID | Frame processor, typically 15 to 30 fps on mid phones (UNVERIFIED) | No, dev build | iOS, Android. No web | Medium: prebuild, pods, worklets, camera permission | VERIFIED active. v2 targets Vision Camera v5 (Nitro). A 2.2.0 pre-release swaps ML Kit for Apple Vision on iOS |
| ML Kit still images | `@react-native-ml-kit/face-detection` 2.0.1 | Same ML Kit fields (rotationX/Y/Z, smilingProbability, eye-open) | Not live. One photo at a time, so maybe 1 to 3 snapshots/s | No, dev build | iOS, Android | Low to medium | VERIFIED, last publish about a year ago |
| expo-face-detector | `expo-face-detector` | smiling, eye-open, yaw/roll, landmarks | Was live via expo-camera legacy | No (never was) | iOS, Android | Dead end | VERIFIED deprecated in SDK 51, removed with face code in SDK 52 |
| MediaPipe in browser / WebView | `@mediapipe/tasks-vision` (FaceLandmarker) in web or `react-native-webview` | 478 landmarks, 52 blendshapes (blink, smile, gaze direction), head pose matrix | About 20 to 30 fps on recent phones with GPU delegate (UNVERIFIED) | Yes via WebView in Expo Go, or plain web | Web, iOS, Android | Low: one HTML page, CDN script | UNVERIFIED this session, widely used |
| MediaPipe native RN | `react-native-mediapipe` (community) | Face landmarker results via frame processor | Unknown | No, dev build | iOS, Android | High, sparse docs | UNVERIFIED, risky for a hackathon |
| TensorFlow.js in RN | `@tensorflow/tfjs-react-native` + face-landmarks-detection | Landmarks only. Smile/blink must be computed (eye aspect ratio, mouth width) | Low, often under 10 fps in RN | Partially, flaky with expo-gl | iOS, Android, web | High | UNVERIFIED, effectively unmaintained for RN |

## Recommended setup

Web / WebView (fastest, works in Expo Go through WebView or as a plain page). Map signals to the game: smile = blendshape mouthSmile > 0.5, blink = eyeBlink spike > 0.6, looking away = eyeLookOut or head yaw beyond about 20 degrees.

```html
<video id="v" autoplay playsinline muted></video>
<script type="module">
import { FaceLandmarker, FilesetResolver } from "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14";
const fs = await FilesetResolver.forVisionTasks("https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm");
const fl = await FaceLandmarker.createFromOptions(fs, {
  baseOptions: { modelAssetPath: "https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task", delegate: "GPU" },
  runningMode: "VIDEO", numFaces: 1, outputFaceBlendshapes: true, outputFacialTransformationMatrixes: true
});
const v = document.getElementById("v");
v.srcObject = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "user" } });
function loop() {
  const r = fl.detectForVideo(v, performance.now());
  const b = Object.fromEntries((r.faceBlendshapes?.[0]?.categories ?? []).map(c => [c.categoryName, c.score]));
  const signal = {
    smile: ((b.mouthSmileLeft ?? 0) + (b.mouthSmileRight ?? 0)) / 2,
    blink: ((b.eyeBlinkLeft ?? 0) + (b.eyeBlinkRight ?? 0)) / 2,
    away: Math.max(b.eyeLookOutLeft ?? 0, b.eyeLookOutRight ?? 0)
  };
  window.ReactNativeWebView?.postMessage(JSON.stringify(signal)); // RN side: onMessage
  requestAnimationFrame(loop);
}
v.onloadeddata = loop;
</script>
```

Native upgrade (dev build only):

```tsx
import { Camera, Face } from 'react-native-vision-camera-face-detector';
<Camera style={{ flex: 1 }} device={device}
  faceDetectionOptions={{ performanceMode: 'fast', classificationMode: 'all' }}
  faceDetectionCallback={(faces: Face[]) => {
    const f = faces[0]; if (!f) return;
    const smile = f.smilingProbability;
    const blink = 1 - (f.leftEyeOpenProbability + f.rightEyeOpenProbability) / 2;
    const away = Math.abs(f.yawAngle) > 20;
  }} />
```

Then `npx expo prebuild` and run from Xcode / Android Studio or EAS. Option names changed between v1 and v2, so check the README for the installed version.

## Gaps and confidence

- fps numbers are not measured here. Test on the demo phone in the first 15 minutes.
- iOS WebView camera access needs `allowsInlineMediaPlayback` and `mediaCapturePermissionGrantType="grant"` on react-native-webview, plus camera usage text. Not tested.
- Whether Rork's preview supports WebView camera or custom native modules is unknown. Ask the teammate early. A hosted web page (Vercel) opened in the phone browser is the safest demo.
- ML Kit has no gaze direction, only head angles. MediaPipe blendshapes do give eye-look scores.
- Overall confidence: medium-high on package status and signals, low on fps.

## Sources

- Expo FaceDetector docs (SDK 51, deprecated, not in Expo Go): https://docs.expo.dev/versions/v51.0.0/sdk/facedetector (accessed 2026-12-04)
- react-native-vision-camera-face-detector npm: https://www.npmjs.com/package/react-native-vision-camera-face-detector (accessed 2026-12-04)
- Its releases (v2.1.0 Sep 2026, v2.2.0-0 Apple Vision pre-release): https://github.com/luicfrr/react-native-vision-camera-face-detector/releases (accessed 2026-12-04)
- @react-native-ml-kit/face-detection npm (2.0.1): https://www.npmjs.com/package/@react-native-ml-kit/face-detection (accessed 2026-12-04)
- Face type and Expo managed workflow error: https://github.com/a7medev/react-native-ml-kit/blob/main/face-detection/index.ts (accessed 2026-12-04)
- Expo SDK 52 dropped face detection (community answer): https://stackoverflow.com/questions/78740927/replacement-for-expo-face-detector (2024-07)
- Expo + vision-camera face tutorial (yaw, pitch, eyes): https://dev.to/yoshan0921/implement-face-detection-app-with-react-native-expo-in-10-minutes-bep (2025-04-15)
- MediaPipe Face Landmarker web guide: https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker/web_js (not fetched this session)
