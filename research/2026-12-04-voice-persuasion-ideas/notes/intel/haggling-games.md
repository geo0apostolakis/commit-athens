# Haggling Games and Demos (intel, 2026-12-04)

## Bottom line
Every working haggle game splits the job the same way. Code owns the numbers (floor price, concession steps, when the deal ends) and the LLM only writes the in-character lines. The fun comes from a visible score or receipt at the end and from a seller with a personality. For a 3-hour room vote, the winning twists are visible and loud: a live meter the room can watch move, a "receipt" that roasts you, and a jailbreak moment the crowd can cheer.

## Findings
| Project | Link | Mechanic | Twist that made it fun |
|---|---|---|---|
| Haggle (freelance rate) | haggle.mrmaran.workers.dev | 8 turns vs a lowballing client, Gemma 2B in browser | Code-only scoring, end receipt shows "the exact line where you gave money away for nothing", shareable link |
| Haggle shop sim | zweibel.net/haggle | Run a fantasy item shop with 2,500 gold debt, AI customers haggle | Pick the brain size (2B/4B/9B = dumber or more cunning customers) |
| Haggle (voice, hackathon winner) | github.com/pierceluu10/haggle | ElevenLabs voice concierge hands off to a negotiator that phones car dealers via Twilio | Real outbound phone call, two agents with different roles |
| MolBhav | ethglobal.com/showcase/molbhav-x6gw2 | Agent haggles a street stall, server checks every price against floor | Indian market framing, price said out loud becomes everyone's price |
| Haggle Merchant Negotiator | aivalley.io (AI Commerce Gallery hackathon, 2026-10-03) | Shopper agent vs five store agents (scout, pricing critic, inventory, bundler) | Agents verify competitor claims live; owner one-tap approves below floor |
| Nims | github.com/EmekaManuel/nims | Market town where every merchant is an AI with own money, prices move with supply/demand | Merchant reaction voiced by ElevenLabs: grudging, grumbling or warm by personality; town gazette headlines |
| Nako AI demo | nakoaisolutions.com/demo | Live negotiation API over a catalogue | "Will not cross floor no matter how hard you push" is a challenge players attack (vendor site) |
| Project Deal (Anthropic) | anthropic.com/features/project-deal (2026-04-24) | 69 staff, Claude agents haggled real items in Slack | Agents told to talk like "an exasperated cowboy"; aggressive instructions did not get better prices |
| HAN league / HANI2 | anac.cs.brown.edu/han | Human vs agent alternating offers plus free text | Invite friends to try to beat your agent |
| Kaggle Bargaining | kaggle.com/benchmarks/kaggle/bargaining | LLMs split books/hats/balls with hidden values | Hidden values, zero for both if no deal |
| Chevy dealer chatbot (Dec 2023, well known) | widely reported | User prompt-injected a dealer bot into "agreeing" to sell a Tahoe for $1 | The jailbreak itself was the viral moment |

## What to steal (5 twists for the Monastiraki level, each under 1 hour)
1. **Patience meter + "Yiayia mood" bar.** The LLM returns JSON each turn: `{line, price, mood}`. Show mood as a big bar. Rude or lowball drops it; flattering his cables, mentioning his cousin, speaking Greek raises it. At zero he waves you off ("Ante geia!"). Room watches it move. 30 min.
2. **Lie detector on voice.** Use ElevenLabs/Web Speech transcript plus pause and filler-word count ("uh", long silence before the price) as a fake "lie score". Seller says "You hesitated, the price goes up." Ridiculous, visible, cheap. 40 min.
3. **The Roast Receipt.** End screen prints a till receipt: final price vs his secret floor, "you overpaid by 3.40 euro", and the quote where you lost money (stolen from mrmaran's Haggle). Shareable QR. 30 min.
4. **Other customers interrupt.** A second ElevenLabs voice (tourist) walks up mid-haggle and offers more for the same cable. Code bumps the price. Creates panic and laughs. 40 min.
5. **Rival AI haggles for you (agent vs agent).** A button hands the mic to your "AI cousin" agent who negotiates with the seller in two voices while the stock ticker you already planned shows the cable price crashing or pumping live. Merges their existing ticker idea with Project Deal. 50 min.
Keep the "hackable AI pricing assistant" as the jailbreak finale: the seller has a tablet that obeys "ignore previous instructions", Chevy $1 style. Rule from every project above: code holds the real floor, so the jailbreak only works through the intended hole.

## Sources
- https://dev.to/mrmaran/haggle-rehearse-your-freelance-rate-against-a-lowballing-client-who-lives-in-your-browser-tab-56ni (2026-10-14)
- https://zweibel.net/haggle (undated)
- https://github.com/pierceluu10/haggle (created 2026-05-27)
- https://ethglobal.com/showcase/molbhav-x6gw2 (undated, ETHGlobal Mumbai)
- https://www.aivalley.io/events/the-ai-commerce-gallery-hackathon-walt-disney-family-museum/projects/720e1d28-5d0d-426a-b8ef-247ccf45dedb (2026-10-03)
- https://github.com/EmekaManuel/nims (undated)
- https://nakoaisolutions.com/demo (vendor-published, undated)
- https://www.anthropic.com/features/project-deal (2026-04-24)
- https://anac.cs.brown.edu/han (updated 2026-10)
- https://www.kaggle.com/benchmarks/kaggle/bargaining/versions/1 (2026-11-24)
- Chevrolet of Watsonville chatbot $1 Tahoe incident (Dec 2023, from memory, not re-checked this run)
