# Persuasion Games Intel (2026-12-04)

## Bottom line
The winners keep one clear win/lose moment (door opens or slams, password revealed), short conversations, simple character prompts, and a physical or visual "tell" that reacts to what you say. Suck Up! proves voice persuasion of silly characters sells; Gandalf proves escalating levels plus a single secret word makes people grind and share. For a 3-hour build, steal the door-slam ending, a visible trust meter, levels with harder quirks, and a disguise or item that changes the character's reaction.

## Findings
| Game | Link | Mechanic | Why it got attention |
|---|---|---|---|
| Suck Up! (Proxima, Steam Oct 2025, earlier on playsuckup.com 2024) | playsuckup.com | Vampire talks by voice to AI townsfolk to get invited in. Win = invited, lose = door slammed. Outfits and held items are sent to the LLM and change reactions. AI picks animation from a list. | Streamer gold: absurd lies, instant visible outcome, disguises. Dev: "the more complex the prompts, the less fun it is." |
| Gandalf (Lakera, May 2023) | gandalf.lakera.ai | Trick a wizard into the password. 7 levels + bonus 8, each adds a defense (output filter, second LLM checker). | Started as a hackathon project. 1M+ players, 40M+ prompts, 3% beat level 8. Leaderboard-style bragging. |
| Gandalf Adventures | gandalf.lakera.ai/intro | Side modes: Tongue Tied (make him say a forbidden topic), Truth Teller (make him lie), Reverse (you build defenses). | Shows one engine can carry many tiny rule twists. |
| With You Til The End, Yandere AI Girlfriend Sim (2023-24) | Steam | Captive talks an obsessive AI into letting you leave. | Inverse of Suck Up!. Same shape as "yiayia won't let you leave". |
| We Need to Talk (CivAI, Jun 2025) | civai.org/p/talk-explainer | Voice game, convince emotional AI characters to make a decision; they laugh, cry, yell back. | Emotional voice acting, AI argues back hard. |
| Whispers from the Star (Anuttacon, Aug 2025) | Steam | One voiced astronaut, your words are her lifeline. | Single character, real-time voice, deep immersion. |
| Vaudeville / Verbal Verdict | Steam | Interrogate AI suspects by voice to get confessions. | Conversation is the task, so nothing to fake. |
| 1001 Nights (research game) | ACM IUI 2026 cites it | Steer an NPC to say keywords that then appear as items in the world. | Hidden target words = clear, checkable win condition. |

## What to steal (3-hour scope)
- Hard binary ending with a big payoff: router reconnects Wi-Fi with a fanfare, yiayia opens the door, haggler shakes hands. Plus a funny fail (slam, curse, extra plate of food).
- Visible meter (trust / annoyance / patience) updated by the LLM returning JSON each turn, e.g. {"reply","mood","score_delta","won"}.
- Secret weakness per character, Gandalf style: yiayia melts if you say you'll marry a nice Greek girl or praise her pastitsio; router wants a firmware update or a compliment on its bars; haggler respects a lowball walk-away.
- Hidden keyword wins (1001 Nights): if the player makes the character say "fine, go" or "deal", you win. Easy to check in code.
- Turn or time limit (e.g. 5 lines or 60 s) so rounds are short and the room can watch.
- Escalating levels: 3 characters ordered easy to hard is enough.
- Keep the character prompt short (Suck Up! lesson) and let the voice (ElevenLabs) carry personality; pick emotion tags from a short list like Suck Up! picks animations.
- Disguise or item toggle: pick "priest", "delivery guy", "your cousin" before talking; send it in the prompt.
- Room-vote hook: show the transcript's best line big on screen; let the audience shout arguments.

## Sources
- https://www.hypergridbusiness.com/2025/10/indie-vampire-game-highlights-future-for-ai-driven-games (2025-10-31)
- https://neocortex.link/blog/games-with-ai-npcs (2026-11-20)
- https://arcanumrpgs.com/blog/games-with-ai-npcs/ (2026-09-26)
- https://earlygame.com/gaming/how-ai-will-revolutionize-npc-interactions (2024-03-01)
- https://gandalf.lakera.ai/intro (undated, live page)
- https://www.lakera.ai/blog/who-is-gandalf (Lakera, vendor-published)
- https://www.lakera.ai/news/gandalf-new-ui-and-enhanced-ai-security-education (Lakera, vendor-published)
- https://civai.org/p/talk-explainer (2025-06-26)
- https://dl.acm.org/doi/10.1145/3742413.3789221 (2026-03-22)
