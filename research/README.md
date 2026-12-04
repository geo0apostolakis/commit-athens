# Research behind Ο Τάκης Ξέρει (Takis Knows)

Takis is a paranoid Monastiraki flea-market seller. You haggle with him by voice while he reads your face through the camera and accuses you of working for the tax office.

Before and during the build we ran 16 research agents in two rounds. They wrote 16 notes (about 17,700 words) from 154 unique sources: research papers, official docs, court cases and market guides. Every claim is marked VERIFIED (primary source or two sources) or UNVERIFIED.

## What the research changed in the game

| Decision | Why | Source note |
|---|---|---|
| Our code owns the price, and the AI only talks | Meta's CICERO and OG-Narrator (2024) split planning from talking. Deal rates rose from 27% to 89% | persuasion/llm-negotiation.md |
| Takis opens at €84.70, not €85 | Precise first offers anchor harder than round ones (Mason et al. 2013) | persuasion/persuasion-science.md |
| Each discount shrinks: `drop = k × (price − hidden floor)` | Shrinking concessions lower the other side's demands (Tey et al. 2021) | persuasion/persuasion-science.md |
| Walking away is the strongest move | Anchoring research plus bazaar guides, Monastiraki included | persuasion/persuasion-science.md |
| Sob stories work once, with a cap per step | LLM sellers give in by default. "Desperate" buyers got about 20% better deals from GPT-4 (NegotiationArena, ICML 2024) | persuasion/llm-negotiation.md |
| One planted hole, "Babis's AI pricing system" | Real chatbots were jailbroken: the $1 Chevy Tahoe (2023), Air Canada held liable (2024). OWASP LLM01 says prompts are not a security boundary | persuasion/llm-negotiation.md, build/character-prompting.md |
| The lie detector is openly fake | People catch lies about 54% of the time (Bond and DePaulo 2006). Looking away and fidgeting barely link to lying (DePaulo 2003). The EU's iBorderCtrl AI lie detector, piloted partly in Greece, was called pseudoscience | persuasion/deception-science.md |
| Voice stress is theatre too | Voice stress analyzers caught 15% of liars in a US jail study (NIJ 2007). The NRC (2003) called the results "not impressive" | ml/voice-emotion.md |
| Face reading with MediaPipe Face Landmarker in the browser | 52 face scores, no key, Apache 2.0. Native options need dev builds, and Hume is invite-only at 3 frames per second | ml/face-ml-web.md, ml/face-ml-mobile.md |
| A Rork Web project | Rork no longer makes new Expo projects. A web build gets the camera, mic and a public link | build/rork-platform.md |
| ElevenLabs `@elevenlabs/react` with client tools and contextual updates | `updatePrice` drives the chart, and `[CAMERA]` updates tell Takis what he sees without forcing a reply | build/voice-agent-mobile.md |
| Prices written out as words in Greek | Greek works in every ElevenLabs voice model. Flash v2.5 is fastest (about 100 ms) but doesn't turn numbers into words | culture/greek-culture.md |
| Push-to-talk and a text box | Open mics in a loud room pick up the speakers and break the conversation | intel/room-vote-wins.md |
| Each character has one emotional weak spot and one loophole | The Suck Up! developer warned that complicated prompts make it less fun, and the Negotiator game used this pattern | intel/persuasion-games.md, intel/viral-ridiculous-voice.md |

## Disclaimer

Takis's lie meter is pure theatre. Science says faces and voices can't reliably tell lies from nerves (DePaulo 2003, NRC 2003, NIJ 2007). That's the joke.

## Notes

**Round 1, the idea (6 agents)**
- [Persuasion games: Suck Up!, Gandalf and others](2026-12-04-voice-persuasion-ideas/notes/intel/persuasion-games.md)
- [ElevenLabs hackathon winners](2026-12-04-voice-persuasion-ideas/notes/intel/elevenlabs-winners.md)
- [Viral ridiculous voice apps](2026-12-04-voice-persuasion-ideas/notes/intel/viral-ridiculous-voice.md)
- [AI haggling games](2026-12-04-voice-persuasion-ideas/notes/intel/haggling-games.md)
- [Winning a room vote](2026-12-04-voice-persuasion-ideas/notes/intel/room-vote-wins.md)
- [ElevenLabs Agents for a fast build](2026-12-04-voice-persuasion-ideas/notes/build/elevenlabs-agents-build.md)

**Round 2, the build (10 agents)**
- [Rork platform](2026-12-04-takis-deep-research/notes/build/rork-platform.md)
- [Voice agent SDKs](2026-12-04-takis-deep-research/notes/build/voice-agent-mobile.md)
- [Prompting Takis, with the full prompt](2026-12-04-takis-deep-research/notes/build/character-prompting.md)
- [Face ML in the browser](2026-12-04-takis-deep-research/notes/ml/face-ml-web.md)
- [Face ML on mobile](2026-12-04-takis-deep-research/notes/ml/face-ml-mobile.md)
- [Voice emotion and stress](2026-12-04-takis-deep-research/notes/ml/voice-emotion.md)
- [Persuasion science: Cialdini, anchoring, Voss, bazaar tactics](2026-12-04-takis-deep-research/notes/persuasion/persuasion-science.md)
- [LLM negotiation research](2026-12-04-takis-deep-research/notes/persuasion/llm-negotiation.md)
- [Deception and interrogation science](2026-12-04-takis-deep-research/notes/persuasion/deception-science.md)
- [Monastiraki, Greek phrases and Greek voice](2026-12-04-takis-deep-research/notes/culture/greek-culture.md)

## Limits

This ran in about 30 minutes during a 3-hour hackathon, so there was no second fact-check round. Some numbers come from a single engine after a rate limit, and each note lists its own gaps. The face cues and price constants are game design choices to tune by playtesting, not science.
