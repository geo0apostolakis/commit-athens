# Greek Culture and Greek Voice for "Ο Τάκης Ξέρει"

Researched 2026-12-04. Claims marked VERIFIED (seen in a source today) or UNVERIFIED (common knowledge, not checked).

## Bottom line

- Speak Greek. ElevenLabs Greek is supported in Eleven v4, v3, Multilingual v2 and Flash v2.5 (VERIFIED, official docs). Use Flash v2.5 or v3 Conversational for the live agent (low latency), v3/v4 for pre-recorded lines with emotion tags.
- Greek speech-to-text is strong. Scribe v2 lists Greek in the "Excellent, 5% WER or less" tier, and Scribe v3 Live (2026-11-10) improved realtime Greek by 77% semantic WER over v2 Realtime (VERIFIED, ElevenLabs blog, vendor-published).
- Set Takis on Abyssinia Square (Πλατεία Αβησσυνίας), the old second-hand heart of Monastiraki. Real, local, and every Athenian student knows it.

## Monastiraki

- The flea market starts at Ifestou (Ηφαίστου) street from Monastiraki Square; side alleys hold antiques, old books, records (VERIFIED, exploringgreece.tv 2023).
- Abyssinia Square was called Manganaria until 1875; the second-hand market moved there around 1910 (VERIFIED, exploringgreece.tv; nomadicniko.com).
- Area nickname "Γιουσουρούμ" (Yusurum), traditionally from a 19th-century merchant of that name (UNVERIFIED, name confirmed as used, origin not checked).
- Under Ottoman rule the area was Athens' commercial center (Staropazaro, Pano and Kato Bazaar) (VERIFIED, exploringgreece.tv).
- Sold: old army helmets and canteens, photos, ship clocks, silverware, vinyl, furniture, junk (VERIFIED, GreekReporter 2023). Ifestou also sells teen gear: boots, military jackets, flags (VERIFIED).
- Sunday is the big market day (VERIFIED, GreekReporter).
- Haggling is expected at stalls and with antique sellers; fixed prices in souvenir shops (UNVERIFIED, common practice).

## Phrases table

| Greek | English meaning |
|---|---|
| Μετρητά μόνο, φίλε μου. | Cash only, my friend. |
| Απόδειξη; Τι απόδειξη; | Receipt? What receipt? |
| Από την εφορία είσαι; | Are you from the tax office? |
| Δείξε μου τα χέρια σου. | Show me your hands. (checking for a POS device) |
| Μάστορα, αυτό είναι αντίκα. | Master, this is an antique. |
| Τελευταία τιμή, για σένα μόνο. | Last price, just for you. |
| Με χαλάς, με καταστρέφεις. | You're ruining me, destroying me. |
| Τι λέει ο νόμος; Ο νόμος λέει άσ' το. | What does the law say? The law says drop it. |
| Γιατί ρωτάς τόσα πολλά; | Why are you asking so much? |
| Πες μου το ΑΦΜ σου πρώτα. | Tell me YOUR tax number first. |
| IRIS; Τι είναι αυτό, λουλούδι; | IRIS? What is that, a flower? |
| Σε ξέρω εγώ, κάπου σε έχω δει. | I know you, I've seen you somewhere. |
| Αυτό ήταν του παππού μου. | This was my grandfather's. |
| Έλα, άνοιξε το μπουφάν. Κάμερα έχεις; | Come on, open your jacket. Got a camera? |
| Δώρο σ' το κάνω, δώσε μόνο είκοσι. | I'm gifting it to you, just give twenty. |

## ElevenLabs Greek

- TTS models with Greek (VERIFIED, elevenlabs.io/docs/overview/models and help center): Eleven v4 (90+ languages), Eleven v3 and v3 Conversational (70+), Multilingual v2 (29), Flash v2.5 (32, ~100 ms median latency, built for Agents).
- Flash v2.5 does not normalize numbers by default, so prices like "20€" may be read oddly. Write prices as words ("είκοσι ευρώ") in prompts (VERIFIED, models doc).
- Scribe STT: Greek in the Excellent tier for Scribe v2 (VERIFIED). Older vendor page shows Scribe v1 Greek FLEURS WER 4.2% vs Whisper Large v3 13.8% (VERIFIED, vendor-published). Scribe v3 Live adds mid-sentence language switching, useful for Greeklish speakers (VERIFIED).
- Greek-accent English voices in the Voice Library: exist as community voices but not checked today (UNVERIFIED). Safer plan: Greek native voice speaking Greek.
- Quality note: Greek stress (τόνος) errors happen on rare words; keep accents in the text (UNVERIFIED, general TTS behavior).

## Jokes that land

- POS-terminal paranoia: Greek shops pushed to accept cards and the tax office checks receipts. "Κάρτα; Θες να με κάψεις;" (Card? You want to burn me?) (UNVERIFIED as stats, widely known meme).
- Tax lottery for receipts (φορολοταρία) and "ζήτα απόδειξη" campaigns: Takis thinks every customer is a mystery shopper.
- "Ο Τάκης ξέρει" as a running line every time he catches you lying.
- The overpriced junk: "Κινητό Nokia 3310, αντίκα, 300 ευρώ."
- Grandfather-object guilt trip, then instantly selling it.
- Room vote tip: let the audience haggle live; the funniest moment is Takis accusing a judge of being εφοριακός.

## Sources

- https://help.elevenlabs.io/hc/en-us/articles/13313366263441-What-languages-do-you-support (accessed 2026-12-04)
- https://elevenlabs.io/docs/overview/models (accessed 2026-12-04)
- https://elevenlabs.io/docs/capabilities/speech-to-text (accessed 2026-12-04)
- https://elevenlabs.io/blog/scribe-v3 (published 2026-11-10, vendor)
- https://elevenlabs.io/speech-to-text/greek (accessed 2026-12-04, vendor)
- https://exploringgreece.tv/en/athens/monastiraki-the-treasures-and-secrets-of-hephaestou-street/61496 (2023-09-14)
- https://greekreporter.com/2023/01/01/monastiraki-flea-market-athens-greece (2023-01-01)
- https://nomadicniko.com/2013/11/07/monastiraki (updated 2026-11-10)
