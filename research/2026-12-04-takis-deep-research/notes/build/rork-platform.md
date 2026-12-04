# Rork platform for "Ο Τάκης Ξέρει"

## Bottom line
Rork no longer creates new Expo / React Native projects (VERIFIED, docs.rork.com/expo). New projects are native Swift (iPhone), native Kotlin (Android) or a Vite + React web app. For a demo that runs from the hosts' laptop through a public link, pick the **Web** tab. Rork publishes it to `<name>.rork.app` in one click. That makes browser libraries usable (MediaPipe Face Landmarker for camera, getUserMedia for mic, ElevenLabs JS/React SDK).

## Findings
1. **Preview modes.** VERIFIED: Web projects get a live in-editor preview and Publish to `*.rork.app` (docs.rork.com/web/rork-web). iPhone projects preview in a cloud iOS Simulator streamed to the browser. Android projects run on a cloud emulator with **no physical camera** (docs.rork.com/android/rork-android). Expo Go QR is only for older Expo projects (rork.com/faq). Simulator minutes cost credits after the monthly pool.
2. **Native modules.** iPhone/Android native apps can use the camera, mic and sensors on a real device, but installing on a phone needs TestFlight, a USB/WebUSB install or an APK (VERIFIED, rork.com/faq). Too slow for a 3-hour hackathon. The web app limits list says "no advanced motion or body tracking" (VERIFIED, docs page). That refers to the native kind. Browser MediaPipe face tracking via getUserMedia should still work in custom code (UNVERIFIED in Rork, standard browser tech).
3. **Built-in AI.** "Rork AI Cloud" gives apps AI text, search, images and voice with no API key, billed from the owner's credits ($1 usage = 5 credits) (VERIFIED, docs.rork.com/billing/credits and rork.com/faq). Older Expo apps used the npm package `@rork-ai/toolkit-sdk` (VERIFIED, npm). Exact call signatures for the web app AI were not found (UNVERIFIED).
4. **npm packages / ElevenLabs.** Web projects are real Vite + React + TypeScript + Tailwind, so any npm package (e.g. `@elevenlabs/react`) can be asked for in chat. External APIs are added by pasting docs and keys into chat (docs.rork.com/features). Keys in a web app are exposed to the browser. Use a Rork backend function or an ElevenLabs agent signed URL (UNVERIFIED for Rork backend on web).
5. **GitHub.** Two-way GitHub sync, **paid plan only** (VERIFIED, docs.rork.com/faq/code-export). No ZIP download.
6. **Pricing gate.** Since 2026-11-23 the Free plan is **Design mode only** (screens, no working app). Building, previewing a working app and publishing need Rork Max from $20/mo for 100 credits (VERIFIED, docs.rork.com/introduction/subscriptions).

## What to do
- Confirm the teammate is on a paid Rork plan. If not, Free only gives mockups. Fallback: build the same Vite + React app locally or in another tool and deploy to Vercel.
- Start a **Web** project. Prompt for a single page: camera feed with MediaPipe Face Landmarker (smile, blink, gaze away), mic via ElevenLabs Conversational AI React SDK as Takis, and a live price chart (e.g. Recharts).
- Publish to `*.rork.app` early (first 30 minutes) and test camera + mic permission on the hosts' laptop browser. HTTPS is required for getUserMedia, rork.app is HTTPS.
- Keep the ElevenLabs key off the client. Use a public agent ID or a small backend to sign URLs.
- Connect GitHub (paid) so a teammate can patch code in Cursor if the agent loops.

## Gaps and confidence
- Not tested hands-on. No confirmation that Rork's agent handles MediaPipe WASM loading cleanly; may need manual fixes after GitHub sync.
- Rork AI Cloud voice details (STT/TTS quality, latency, Greek support) unknown.
- Overall confidence: high on platform shape and pricing (official docs, dated Nov 2026), medium on the web-camera/ElevenLabs path working inside Rork.

## Sources
- https://docs.rork.com/expo (accessed 2026-12-04)
- https://docs.rork.com/web/rork-web (accessed 2026-12-04)
- https://docs.rork.com/android/rork-android (accessed 2026-12-04)
- https://rork.com/faq (accessed 2026-12-04)
- https://docs.rork.com/introduction/subscriptions (updated 2026-11-23)
- https://docs.rork.com/billing/credits (accessed 2026-12-04)
- https://docs.rork.com/faq/code-export (accessed 2026-12-04)
- https://docs.rork.com/features (accessed 2026-12-04)
- https://www.npmjs.com/package/@rork-ai/toolkit-sdk (updated 2026-09-21)
