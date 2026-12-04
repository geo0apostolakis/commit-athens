# Voice Emotion and Voice Stress for "Ο Τάκης Ξέρει"

Researched 2026-12-04.

## Bottom line

- Build the "polygraph" from two cheap signals. Live loudness and pitch from the Web Audio API (AnalyserNode plus the `pitchy` package), and transcript cues (filler words, hedges, pauses, speech rate) from the speech-to-text you already run for the ElevenLabs conversation.
- Skip real speech emotion models for a 2-hour build. Browser SER models are heavy, and on phones (Expo native) Web Audio is not available without extra native modules (UNVERIFIED for current Expo SDK).
- Voice stress analysis does not detect lies. Government-funded tests put commercial analyzers at roughly chance. Show it as a joke meter, with a disclaimer.

Disclaimer line for the demo: "Τάκης' lie meter is pure theatre. Science says voice stress analysis can't tell lies from nerves (NRC 2003, NIJ 2007)."

## Options table

| Option | What it gives | Runs where | Effort | Status |
|---|---|---|---|---|
| Web Audio `AnalyserNode` (RMS of time-domain data) | Loudness, voice activity, pauses | Any browser incl. Expo web | 15 min | VERIFIED (standard Web API) |
| `pitchy` (McLeod pitch method, npm) | Pitch in Hz plus clarity per frame | Browser | 20 min | UNVERIFIED version details |
| `meyda` (npm) | RMS, spectral centroid, ZCR, MFCC per frame | Browser | 30 min | UNVERIFIED version details |
| aubio.js (WASM) | Pitch, onsets, tempo | Browser | 45 min, WASM setup | UNVERIFIED |
| Hugging Face wav2vec2 SER (e.g. superb/wav2vec2-base-superb-er) | 4 to 8 emotion labels from a clip | Server or Inference API; in-browser via transformers.js is heavy | 1 to 2 h | UNVERIFIED for in-browser speed |
| SpeechBrain emotion-recognition-wav2vec2-IEMOCAP | 4 emotion labels | Python server only | 1 to 2 h | UNVERIFIED |
| Hume AI Expression Measurement (prosody model) | Dozens of vocal emotion scores, streaming WebSocket | Cloud API, needs key | 1 h | UNVERIFIED pricing and free tier today |
| Transcript heuristics | Fillers, hedges, rate, pauses | Anywhere, pure JS | 20 min | VERIFIED (just string math) |

Native Expo (iOS/Android) has no AnalyserNode. Options there are `expo-av` / `expo-audio` metering (dB level while recording) for loudness only, or running the app as web for the demo. UNVERIFIED for the exact API name in the current Expo SDK.

## Stress score formula

Compute per user turn, all inputs clamped to 0..1, output 0..100.

Baseline: the first 5 seconds of speech (or the opening "hello") sets `pitch0` (median Hz) and `loud0` (median RMS).

- `pitchUp = clamp((medianPitch - pitch0) / (0.25 * pitch0))` (a 25% rise maxes it)
- `pitchJitter = clamp(stdev(pitch) / (0.15 * pitch0))`
- `loudSwing = clamp(stdev(rms) / loud0)`
- `fillers = clamp(fillerCount / words * 10)` with fillers: ehm, uh, um, er, like, you know, εεε, εμ, ε, ας πούμε, δηλαδή, ξέρεις, κοίτα
- `hedges = clamp(hedgeCount / 3)` with hedges: maybe, I think, kind of, honestly, to be honest, I swear, ίσως, νομίζω, μάλλον, ειλικρινά, στο ορκίζομαι, πίστεψέ με
- `pause = clamp((longestPauseMs - 400) / 1600)` (pause = RMS under threshold for > 400 ms)
- `rate = clamp(abs(wordsPerSec - 2.5) / 1.5)` (normal speech about 2 to 3 words per second; too fast or too slow both count)

`stress = 100 * (0.20*pitchUp + 0.10*pitchJitter + 0.10*loudSwing + 0.25*fillers + 0.15*hedges + 0.10*pause + 0.10*rate)`

Smooth the needle with `shown = 0.8*shown + 0.2*stress` per frame so it wobbles like a polygraph pen. Add a small random jitter (plus or minus 3) for drama. Fire Τάκης lines at thresholds: over 60 "Ψέματα λες!", over 80 "Ο Τάκης ξέρει."

Pitch for adult speech sits around 80 to 300 Hz. Ignore frames with pitchy clarity under 0.9 or outside that band.

## What the science says

- National Research Council (2003), The Polygraph and Lie Detection: voice stress techniques "have not demonstrated" useful accuracy; "the practical performance of voice stress analysis for detecting deception has not been impressive" and there is "little or no scientific basis" for voice instruments as a polygraph alternative. It also notes meta-analytic links between lying and higher pitch and vocal tension, but weak and inconsistent. VERIFIED (NAP chapter 6, plus a secondary review quoting p.168).
- Damphousse et al. (2007), NIJ-funded jail study, 319 arrestees, deception checked against urinalysis: LVA and CVSA detected deceivers only 15% of the time on average (LVA 21%, CVSA 8%), about chance; poor reliability between examiners. A side effect: people lied less when they believed the machine worked (the "bogus pipeline" effect). VERIFIED (NIJ abstract and full report PDF).
- Harnsberger et al. (2009), J. Forensic Sciences: LVA hit rates near chance (42 to 56%), false positives 40 to 65%. VERIFIED (journal abstract).
- Horvath et al. (2013), J. Forensic Sciences: LVA operators 48% right on truth-tellers, 25% on liars. VERIFIED (journal abstract).
- Air Force Research Lab for NIJ (2002): commercial units detect some stress, but detecting deception "was not proven". VERIFIED (NIJ abstract).
- NRC 2010 workshop summary cites a Defense Intelligence Agency review (Bhatt and Brandon 2009) of two dozen studies over 30 years: voice stress tools perform no better than chance. VERIFIED (NAP).

Fun fact you can use on stage: the bogus pipeline effect means a fake lie detector can make people more honest, which is exactly Τάκης' trick.

## Gaps and confidence

- High confidence on the science (several primary, government-funded sources agree).
- Medium confidence on library choices. pitchy, meyda and AnalyserNode are well known, but versions and Rork/Expo web compatibility were not tested today.
- Not checked: Hume AI current pricing and free credits; transformers.js latency for wav2vec2 SER on a laptop; exact Expo audio metering API.
- Filler and hedge lists and the weights are made up for fun, not validated.

## Sources

- National Research Council (2003), The Polygraph and Lie Detection, ch. 6. https://www.nationalacademies.org/read/10420/chapter/8 (2003)
- Damphousse et al., Assessing the Validity of Voice Stress Analysis Tools in a Jail Setting, NIJ. https://www.ojp.gov/pdffiles1/nij/grants/219031.pdf (2007-05) and https://nij.ojp.gov/library/publications/assessing-validity-voice-stress-analysis-tools-jail-setting (2007-06)
- Haddad et al., Investigation and Evaluation of Voice Stress Analysis Technology, NIJ. https://nij.ojp.gov/library/publications/investigation-and-evaluation-voice-stress-analysis-technology-final-report (2002-02)
- Harnsberger et al., Stress and Deception in Speech: Evaluating Layered Voice Analysis. https://onlinelibrary.wiley.com/doi/10.1111/j.1556-4029.2009.01026.x (2009-05)
- Horvath et al., Accuracy of Auditors' and LVA Operators' Judgments. https://onlinelibrary.wiley.com/doi/10.1111/1556-4029.12066 (2013-03)
- NRC (2010), Field Evaluation in the Intelligence and Counterintelligence Context. https://www.nationalacademies.org/read/12854/chapter/3
- Bull et al. review quoting NRC p.168. https://dl.icdst.org/pdfs/files/4f7329e112c067a7f53cb3e9cf862822.pdf (2004)
