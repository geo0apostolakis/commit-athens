# Voice agent options for Expo / React Native (Ο Τάκης Ξέρει)

Researched 2026-12-04. VERIFIED means confirmed in official ElevenLabs docs on that date. UNVERIFIED means from memory or community sources, so test it before relying on it.

## Bottom line

- `@elevenlabs/react-native` needs LiveKit WebRTC native modules. It runs only in an Expo development build and does NOT run in Expo Go (VERIFIED). If Rork only previews in Expo Go, the native SDK will not work in the live demo without an EAS dev build (about 10 to 20 minutes of build time, UNVERIFIED).
- Safest path in 3 hours is to run the ElevenLabs agent inside a web page (`@elevenlabs/react` or the embed widget) and show it in a `react-native-webview`, or just demo the Expo web build in a phone browser. Same agent, same voice, no native build. Camera face reading can live in that same web page.
- Whatever the transport, the API is the same. `ConversationProvider` + `useConversation`, `clientTools` for the price chart, `sendContextualUpdate("player smiled")` for face events, and `overrides` for prompt and first message (VERIFIED, the RN package re-exports the React SDK hooks).

## Options table

| Option | Works in Expo Go | Voice quality / prize fit | Setup time | Notes |
|---|---|---|---|---|
| `@elevenlabs/react-native` (WebRTC via LiveKit) | No, dev build only (VERIFIED) | Best, full ElevenLabs Agent | 30 to 60 min incl. EAS build (UNVERIFIED) | Needs RN 0.79+ or `unstable_enablePackageExports` (VERIFIED) |
| `@elevenlabs/react` in a WebView or Expo web build | Yes via WebView (mic permission in WebView is the risk, UNVERIFIED) | Same agent | 20 to 40 min | Simplest: open the web page in mobile Safari/Chrome for the demo |
| ElevenLabs embed widget (`<elevenlabs-convai agent-id=...>`) | Same as WebView | Same agent, less control | 10 min | Harder to wire chart and face events (UNVERIFIED) |
| DIY loop: expo-speech-recognition or ElevenLabs Scribe STT, then LLM, then ElevenLabs TTS played with expo-audio | STT via expo-speech-recognition needs a dev build; record-then-upload with expo-audio works in Expo Go (UNVERIFIED) | Uses ElevenLabs TTS, still prize relevant | 60+ min | Turn-based, 1.5 to 3 s per turn (UNVERIFIED), natural push-to-talk |
| OpenAI Realtime (comparison) | WebRTC, dev build or web | Not ElevenLabs | n/a | Often quoted at roughly 300 to 800 ms voice-to-voice (UNVERIFIED) |
| Hume EVI (comparison) | WebSocket, web easier | Reads vocal emotion, fits "Takis knows" | n/a | Not ElevenLabs, splits the prize story |
| Vapi (comparison) | Has RN SDK, also native deps (UNVERIFIED) | Can use ElevenLabs voices | n/a | Extra vendor layer |

ElevenLabs Agents latency is commonly stated as sub-second turn taking with Flash TTS models around 75 ms model time (UNVERIFIED, vendor marketing figure).

## Recommended code

Agent setup in the ElevenLabs dashboard: create agent "Takis", Greek voice, prompt as the flea-market seller, add client tool `set_price` with param `price` (number) and `reason` (string). Mark it non-blocking.

Same code for web (`@elevenlabs/react`) and native (`@elevenlabs/react-native`), only the import changes (VERIFIED).

```tsx
import { ConversationProvider, useConversation } from "@elevenlabs/react"; // or "@elevenlabs/react-native"

function Takis({ onPrice }: { onPrice: (p: number) => void }) {
  const convo = useConversation({
    clientTools: {
      set_price: ({ price, reason }: { price: number; reason: string }) => {
        onPrice(price);               // push point to the live chart
        return "price shown";
      },
    },
    overrides: {
      agent: {
        firstMessage: "Έλα φίλε, τι κοιτάς; Αυτό είναι αντίκα!",
      },
    },
    onError: (e) => console.error(e),
  });

  // call from the face detector, throttled to e.g. once per 3 s
  const reportFace = (emotion: string) =>
    convo.sendContextualUpdate(`Player face: ${emotion}. Use it in your next haggle line, do not reply only to this.`);

  return (
    <button onClick={() => convo.status === "connected"
      ? convo.endSession()
      : convo.startSession({ agentId: "YOUR_PUBLIC_AGENT_ID" })}>
      {convo.status === "connected" ? "Φύγε" : "Παζάρεψε"}
    </button>
  );
}

export default (p: any) => <ConversationProvider><Takis {...p} /></ConversationProvider>;
```

Notes:
- Overrides must be enabled per field in the agent's Security settings or the session is rejected (UNVERIFIED in this pass, documented behaviour in earlier SDK versions). The exact override key shape (`overrides.agent.firstMessage` vs flat) changed between versions; check the installed version's types.
- Public agent plus `agentId` needs no backend. For a private agent, fetch a `conversationToken` (WebRTC) or `signedUrl` (WebSocket) from a server holding the API key. Never ship the key in the app (VERIFIED).
- `sendUserMessage` makes the agent take a turn; `sendContextualUpdate` does not (VERIFIED). Use the second for face events so Takis is not interrupted every frame.
- Native install: `npm install @elevenlabs/react-native @livekit/react-native @livekit/react-native-webrtc livekit-client`, add `NSMicrophoneUsageDescription` and Android `RECORD_AUDIO` (VERIFIED).

## Loud-room setup

- Push-to-talk. Bind a hold button to the controlled `micMuted` / `isMuted` prop: muted by default, unmuted while held (VERIFIED that the prop exists).
- Use earphones or a lav mic on the demo phone. Phone speaker plus room noise is the most likely failure.
- In the agent's turn settings, lower eagerness / raise turn timeout and keep interruptions off or less sensitive so crowd noise does not cut Takis off (setting names UNVERIFIED, check the dashboard Advanced tab).
- WebRTC transport gives browser/OS echo cancellation and noise suppression by default (UNVERIFIED for WebView on iOS).
- Keep a text fallback with `sendUserMessage` (a "say it" box) in case the room is too loud.
- Have the agent speak short lines; prompt it to max 2 sentences per turn.

## Gaps and confidence

- Unknown whether Rork can produce or run an EAS dev build during the event. Ask a Rork mentor or check early. If not, go web/WebView.
- WebView mic permission on iOS (`mediaCapturePermissionGrantType` in react-native-webview) not tested here.
- Latency figures are vendor or community numbers, not measured.
- Overall confidence: high on SDK facts (from official docs), medium on Rork and WebView behaviour, low on latency numbers.

## Sources

- ElevenLabs React Native SDK docs, https://elevenlabs.io/docs/agents-platform/libraries/react-native (read 2026-12-04)
- ElevenLabs React SDK docs (client tools, overrides, sendContextualUpdate, tokens), https://elevenlabs.io/docs/agents-platform/libraries/react (read 2026-12-04)
- Expo example linked from the RN docs, https://github.com/elevenlabs/packages (referenced 2026-12-04, not opened)
