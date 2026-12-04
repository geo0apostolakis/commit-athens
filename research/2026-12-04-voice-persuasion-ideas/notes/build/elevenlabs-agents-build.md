# ElevenLabs Agents build notes (2026-12-04)

## 1. SDK and starting a session (VERIFIED)
Package `@elevenlabs/react` (re-exports `@elevenlabs/client`). Newer API needs a `ConversationProvider`.
```tsx
"use client";
import { ConversationProvider, useConversationControls, useConversationStatus } from "@elevenlabs/react";
export default function Page() {
  return (<ConversationProvider clientTools={tools} onMessage={m => console.log(m)}><Agent/></ConversationProvider>);
}
function Agent() {
  const { startSession, endSession } = useConversationControls();
  const { status } = useConversationStatus();
  return status === "connected"
    ? <button onClick={endSession}>End</button>
    : <button onClick={async () => { await navigator.mediaDevices.getUserMedia({ audio: true });
        startSession({ agentId: process.env.NEXT_PUBLIC_AGENT_ID! }); }}>Start</button>;
}
```
`useConversation()` still exists (convenience hook, also needs the provider). Public agent = agentId only; private agent needs a signed URL / conversation token from your backend (never ship the API key).

## 2. Client tools (VERIFIED shape, UNVERIFIED exact dashboard field names)
In the SDK, object of functions keyed by the tool name configured on the agent:
```ts
const tools = {
  setPersuasion: ({ score }: { score: number }) => { setMeter(score); return "ok"; },
  letYouGo: () => { setWon(true); return "done"; },
};
```
On the agent (dashboard Tools > Add tool > Client, or API): name `setPersuasion`, param `score` number required, description "Call after every user turn with 0-100". Tick "wait for response" only if the agent needs the return value. Prompt must tell the agent to call it every turn.
API tool JSON (UNVERIFIED, from memory of schema): `{"type":"client","name":"setPersuasion","description":"...","parameters":{"type":"object","properties":{"score":{"type":"number"}},"required":["score"]},"expects_response":false}`.
Backup for the meter: parse `onMessage` agent text or score server-side, in case the LLM forgets to call the tool.

## 3. Overrides (VERIFIED)
Disabled by default. Dashboard: agent > Security tab > enable System prompt, First message, Language, Voice ID. Or API `platform_settings.overrides.conversation_config_override.agent.{first_message,language,prompt.prompt}=true`, `tts.voice_id=true`. Unenabled override = error.
```ts
startSession({ agentId, overrides: {
  agent: { prompt: { prompt: CHARACTER_PROMPT }, firstMessage: "Who dares disturb me?", language: "en" },
  tts: { voiceId: "VOICE_ID" } } });
```
One agent + overrides per character = no need to create many agents. Docs now recommend Dynamic Variables for injected data.

## 4. Create agent via REST (endpoint VERIFIED, body partly UNVERIFIED)
`POST https://api.elevenlabs.io/v1/convai/agents/create`, header `xi-api-key`, returns `{agent_id}`.
```json
{ "name": "Persuasion boss",
  "conversation_config": {
    "agent": { "first_message": "Hmph.", "language": "en",
      "prompt": { "prompt": "You are ...", "tools": [ /* client tool objects above */ ] } },
    "tts": { "voice_id": "VOICE_ID" } },
  "platform_settings": { "overrides": { "conversation_config_override": {
    "agent": { "first_message": true, "language": true, "prompt": { "prompt": true } },
    "tts": { "voice_id": true } } } } }
```
Faster in 3 hours: build the one agent in the dashboard.

## 5. Sound effects, Voice Design, limits
- Sound effects (VERIFIED): `POST /v1/sound-generation` `{"text":"...","duration_seconds":0.5-30,"loop":false}`, models eleven_text_to_sound_v2/v3, returns mp3. Pre-generate win/lose stings before demo, do not call live.
- Voice Design (UNVERIFIED): `POST /v1/text-to-voice/design` with `voice_description` gives previews, then `POST /v1/text-to-voice` to save a voice_id. Do it before the demo.
- Limits (UNVERIFIED, check pricing page): free tier ~15 agent minutes/month and low concurrency (few simultaneous calls); a long demo plus testing can burn it. Get a paid starter plan or extra key. Latency roughly sub-second turn with Flash models; multilingual model is slower.

## 6. Greek (VERIFIED partly)
Default agent is English + Flash v2 (English-only). Adding languages switches to multilingual v2.5; "All" = 31 languages (Greek is in ElevenLabs' supported list, UNVERIFIED for agents specifically). Set `language: "el"` with override or Additional Languages and pick a Greek-native voice. Language detection can be enabled.

## Sources
- https://elevenlabs.io/docs/agents-platform/libraries/react
- https://elevenlabs.io/docs/agents-platform/customization/tools/client-tools
- https://elevenlabs.io/docs/agents-platform/customization/personalization/overrides
- https://elevenlabs.io/docs/api-reference/agents/create
- https://elevenlabs.io/docs/api-reference/text-to-sound-effects/convert
- https://elevenlabs.io/docs/agents-platform/customization/language
