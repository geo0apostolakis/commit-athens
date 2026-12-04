# Voice persuasion ideas for Commit Athens 2

Researched 2026-12-04 by 6 agents in one wave (time-critical, no wave 2).

## Answer
Keep "Πείσε Με". Persuading a voiced character is a proven idea: Suck Up! went viral with it, and ElevenLabs hackathons have rewarded it (PersuAIsion, Dealwise, a haggling game in Singapore). Our edge is funny Greek characters and a live volunteer in the room.

## Upgrades from the research
1. Each character gets two weak spots, one emotional and one loophole (Negotiator game). Yiayia melts if you praise her pastitsio, and "you said I can't leave hungry, I'm full" is a loophole.
2. The character's flaws are the content (O2 Daisy). Yiayia mishears and goes off on tangents, and her pauses ("wait, let me find my glasses") hide the AI's lag.
3. One peak moment the room remembers (GibberLink). The haggler's AI cousin gets prompt-injected live and glitches.
4. Code holds the score and the prices, and the AI only plays the character (every haggle game). The meter is clamped in code.
5. A roast receipt at the end shows the line where you lost (mrmaran's Haggle).
6. Stretch goal is a rival tourist with a second voice who outbids you.
7. Keep the rules simple (Suck Up! dev: "the more complex the prompts, the less fun it is").

## Build
- One ElevenLabs agent with overrides (prompt, first message, voice) plays every character. Overrides are off by default and must be enabled in the agent's Security tab.
- `@elevenlabs/react`, `startSession({ agentId, overrides })`, client tools `setPersuasion({score})` and `letYouGo()`.
- Sound effects pre-generated with POST /v1/sound-generation.
- Polish one level end to end first, then the rest.

## Demo
- Wow within 90 seconds, then a volunteer from the room plays, and a QR code lets the room play on phones.
- Loud room. Use push-to-talk, mute the mic while the character speaks, show a live transcript with a text box fallback, and keep a backup video in a tab.

## Notes
- notes/intel/persuasion-games.md
- notes/intel/elevenlabs-winners.md
- notes/intel/viral-ridiculous-voice.md
- notes/intel/haggling-games.md
- notes/intel/room-vote-wins.md (has a 5-minute demo script)
- notes/build/elevenlabs-agents-build.md (code snippets)
