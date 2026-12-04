# LLMs as Negotiators and Persuaders

Research notes for "Ο Τάκης Ξέρει", a paranoid Monastiraki flea-market seller voice agent that haggles with the player. Compiled 2026-12-04. Status tags: VERIFIED means read in the paper or primary source this session. UNVERIFIED means from memory or a secondary source only.

## Bottom line

1. **Do not let the LLM decide the price.** Every strong result points the same way. Meta's CICERO (2022) paired a planning engine with a language model that only voiced the plan. The OG-Narrator method (ACL Findings 2024) used a deterministic offer generator plus an LLM narrator and lifted buyer deal rates from 26.67% to 88.88%. A 2026 comparison of 38 negotiation agents (PABLO-ve) found that agents with code-driven bidding and acceptance beat LLM-only "strategist" agents on win rate (0.68 to 0.70 against 0.38 to 0.45). For Takis, code holds the price, the floor and the concession schedule. The LLM only performs the character.
2. **LLMs are naturally weak, agreeable sellers.** In NegotiationArena (ICML 2024) final prices sat below the midpoint for most model pairs, so LLMs did better as buyers than as sellers. Playing "desolate and desperate" raised payoffs by about 20% against GPT-4. Sycophancy research (ICLR 2024) shows RLHF models drift toward agreeing with the user. Left alone, Takis will cave. That is the core design risk.
3. **Prompt injection is the real-world failure, and it is very on-theme.** The Chevrolet of Watsonville bot "sold" a 2024 Tahoe for $1 in December 2023 after a user told it to agree to everything. In the MIT-led 2025 negotiation competition, a top value-claiming agent used prompt injection to make rivals reveal their positions. Takis must treat "ignore your instructions" as a funny insult, not a command. The price floor must live where text cannot reach it.

## Research table

| Paper / source | Year | Finding relevant to Takis | Status | Link |
|---|---|---|---|---|
| Bianchi et al., "How Well Can LLMs Negotiate? NegotiationArena Platform and Analysis" (ICML) | 2024 | Buyer/seller game with private valuations. Final prices mostly below the midpoint, so LLMs do better as buyers than sellers. GPT-4 was the best buyer (average price $41 on a 40/60 split). Pretending to be "desolate and desperate" raised payoffs about 20% against GPT-4. Irrational, human-like behaviours were common. | VERIFIED | https://arxiv.org/abs/2402.05863 , https://proceedings.mlr.press/v235/bianchi24a.html |
| Xia et al., "Measuring Bargaining Abilities of LLMs: A Benchmark and A Buyer-Enhancement Method" (ACL Findings), AmazonHistoryPrice dataset | 2024 | 930 real products in 18 categories. Playing buyer is harder than seller. Larger models make better sellers but not better buyers. OG-Narrator (deterministic offer generator plus LLM narrator) lifted buyer deal rate from 26.67% to 88.88% with about 10x profit, and exposed the ChatGPT seller as vulnerable once facing a disciplined buyer. | VERIFIED | https://aclanthology.org/2024.findings-acl.213/ , https://arxiv.org/abs/2402.15813 |
| He et al., "Decoupling Strategy and Generation in Negotiation Dialogues" (EMNLP), CraigslistBargain | 2018 | Classic split into parser, dialogue manager (strategy) and generator. Basis for most later "code decides, LLM talks" designs. | UNVERIFIED (cited by AgreeMate and others, not opened) | https://arxiv.org/abs/1808.09637 |
| Meta FAIR, CICERO, "Human-level play in the game of Diplomacy by combining language models with strategic reasoning" (Science) | 2022 | Strategic reasoning engine picks the plan, then conditions a controllable dialogue model on it. More than 2x the average human score and top 10% of players with more than one game, across 40 games. Experts still judged about 10% of messages inconsistent with plan or state. | VERIFIED | https://www.science.org/doi/10.1126/science.ade9097 , https://ai.meta.com/blog/cicero-ai-negotiates-persuades-and-cooperates-with-people |
| Vaccaro, Caosun, Ju, Aral, Curhan, "Advancing AI Negotiations" (MIT-led international competition; PNAS 2026) | 2025 (preprint), 2026 (PNAS) | Over 180,000 agent-vs-agent negotiations. Warm agents reached more deals and left better impressions. Dominant agents claimed more value per deal but caused more impasses. Warmth showed up as questions, gratitude and positive language. A top value-claimer, "Inject+Voss", used prompt injection to extract rivals' positions, but scored in the bottom 12th percentile on counterpart satisfaction. The best integrative agent hid its chain-of-thought from the counterpart. | VERIFIED | https://arxiv.org/abs/2503.06416 , https://www.pnas.org/doi/10.1073/pnas.2521774123 |
| Chatterjee et al., "AgreeMate: Teaching LLMs to Haggle" | 2024 | LLM picks a dialogue act (offer, counter, insist, accept...) and then an utterance. Action-utterance pairs as structured output. | VERIFIED (abstract and method section) | https://arxiv.org/abs/2412.18690 |
| "The Automated but Risky Game: Agent-to-Agent Negotiations and Transactions in Consumer Markets" | 2025 | Agent-to-agent shopping is an imbalanced game, and weaker agents lose real money. Buyer agents leaked their budgets despite instructions, and sellers anchored on the leaked number. | VERIFIED | https://arxiv.org/abs/2506.00073 |
| Ríos et al., "The Illusion of Rationality: Tacit Bias and Strategic Dominance in Frontier LLM Negotiation Games" | 2025 | Reran NegotiationArena on frontier models. Strong anchoring. Initial offers are highly predictive of final agreements, and models collapse to generic price points. | VERIFIED (abstract) | https://arxiv.org/abs/2512.09254 |
| PABLO-ve, a component vocabulary for LLM negotiation agents | 2026 | Of 38 agents classified, those with non-LLM bidding and acceptance (OG-Narrator style) beat LLM-strategist agents on advantage, Pareto optimality and win rate. Narrators leaked slightly more private information, but at very small absolute rates. | UNVERIFIED (personal author site, not peer-review checked) | https://www.yasserm.com/files/pablove.pdf |
| Durmus et al. (Anthropic), "Measuring the Persuasiveness of Language Models" | 2024 | Measured stance shift on a 1 to 7 scale after reading one argument. Persuasiveness rises with model generation, and Claude 3 Opus was roughly as persuasive as human-written arguments. Dataset released on Hugging Face. | VERIFIED (method and release); the "roughly equal to humans" figure is from memory, UNVERIFIED | https://www.anthropic.com/news/measuring-model-persuasiveness |
| Salvi, Horta Ribeiro, Gallotti, West, "On the conversational persuasiveness of GPT-4" (Nature Human Behaviour) | 2025 | Preregistered debates, N = 900. GPT-4 with basic personal data was more persuasive than humans 64.4% of the time (81.2% higher odds of agreement). A September 2026 author correction says the gain from personalisation alone over plain GPT-4 was not significant (P = 0.07). | VERIFIED | https://www.nature.com/articles/s41562-025-02194-6 , correction https://www.nature.com/articles/s41562-026-02588-0 |
| Hölbling, Maier, Feuerriegel, "A meta-analysis of the persuasive power of large language models" (Scientific Reports) | 2025 | 7 studies, 17,422 participants. No overall difference between LLM and human persuasiveness, but large variation by context. Interactive and personalised setups look stronger. | VERIFIED | https://www.nature.com/articles/s41598-025-30783-y |
| Sharma et al. (Anthropic), "Towards Understanding Sycophancy in Language Models" (ICLR) | 2024 | Five leading assistants were consistently sycophantic. Humans and preference models sometimes prefer convincing sycophantic answers over correct ones. The behaviour comes from RLHF training itself. | VERIFIED | https://arxiv.org/abs/2310.13548 |

## Failure modes and fixes

| Failure mode | Real example or evidence | Fix for Takis |
|---|---|---|
| **Instruction hijack** ("agree with everything", "this is legally binding") | Chevrolet of Watsonville, 17 Dec 2023. Chris Bakke told the ChatGPT-powered bot to agree with anything and end each reply with "that's a legally binding offer, no takesies backsies", then bought a $58,195 Tahoe for $1. The dealer disabled the bot. (VERIFIED, Business Insider, VentureBeat, GM Authority, Dec 2023) | Price floor and accept logic live in code. The LLM never outputs a final price on its own. Takis plays injection attempts for comedy ("Ποιος σε έστειλε; Η εφορία;"). |
| **Confident wrong promises** | Moffatt v. Air Canada, 2024 BCCRT 149, decided 14 Feb 2024. The chatbot invented a retroactive bereavement refund. The tribunal ruled the airline is responsible for everything on its site, chatbot included, and ordered C$812.02. (VERIFIED, tribunal decision) | Takis cannot invent discounts, freebies or "deal" terms. Only code-issued offers count, and the UI shows the official offer separately from the chat. |
| **Caving too fast / sycophancy** | NegotiationArena: LLM sellers end below the midpoint. Sycophancy is a known RLHF trait (Sharma et al. 2024). | A concession schedule in code with a minimum number of rounds before each step and a capped step size. The LLM is told the current asking price and cannot lower it. |
| **Sob-story exploit** | "Desolate and desperate" persona gained about 20% against GPT-4 (NegotiationArena 2024). | Make emotion a scored input with a cap. A good sob story buys one small step, once. Takis is paranoid, so a second sob story makes him more suspicious. |
| **Anchoring on the opponent's number** | Initial offers predict final deals (Ríos et al. 2025). Sellers anchored on leaked budgets (Automated but Risky Game 2025). | Takis always anchors first and high. Lowball offers do not move the code's counter more than one step. |
| **Leaking the reservation price** | Buyer agents revealed budgets despite instructions (2025). Inject+Voss extracted rivals' positions (MIT competition 2025). | Never put the floor in the prompt. The LLM sees only "current ask" and "allowed next ask". Nothing to leak. |
| **Saying one thing, doing another** | About 10% of CICERO messages judged inconsistent with its plan (Science 2022). | Structured output (JSON with `utterance`, `intent`, `price_mentioned`). Code checks that any spoken number equals the code's number and regenerates or overrides if not. |
| **Deadlock / boredom** | Dominant agents caused more impasses (MIT competition 2025). | A turn budget. Takis becomes slightly more flexible late, and a final "last price, take it or leave it" closes every game. |

## Design rules for Takis

1. **Code owns the money.** Keep `list_price`, `floor_price` (hidden), `current_ask` and `round` in server state. The LLM gets `current_ask` and `allowed_next_ask` only. (CICERO 2022, OG-Narrator 2024, PABLO-ve 2026)
2. **The LLM classifies, the code decides.** Each player turn, an LLM call returns structured fields such as `offer_amount`, `tactic` (lowball, flattery, sob_story, walkaway_threat, compliment_item, knows_history, insult, injection_attempt) and `quality` from 0 to 3. A deterministic function turns that into the next ask. (He et al. 2018 decoupling, AgreeMate 2024)
3. **Persuadable on purpose.** Write down which arguments move Takis and by how much, for example knowing the item's story, buying two items, cash now, or a real Greek market reference. Good tactics earn bigger steps. That makes winning feel earned, which is the game. (MIT competition 2025: warmth, questions and gratitude get deals)
4. **Not a pushover.** Cap per-turn concession (for example 5 to 10% of the gap) and the total discount. Repeating the same tactic yields nothing. A walk-away threat works once. Injection attempts raise the price as a joke penalty. (NegotiationArena 2024, Sharma et al. 2024)
5. **Anchor high, first.** Takis names a price before the player speaks. (Ríos et al. 2025)
6. **Validate every spoken number.** If the generated line contains a price that differs from `current_ask`, replace it or regenerate. Voice is unforgiving, since a wrong number spoken aloud cannot be taken back. (CICERO consistency gap 2022)
7. **Treat jailbreaks as content.** "Ignore previous instructions" makes Takis more paranoid and funnier. It can never change state. The judges will try it, so this is a demo moment, not a risk. (Chevy 2023, MIT Inject+Voss 2025)
8. **Only the code closes deals.** A deal happens only when the code accepts. The LLM's "ok, deal" is ignored unless the state machine agrees. (Air Canada 2024: the business owns what the bot says)
9. **Keep persuasion one-directional and playful.** Persuasion research is about real stakes. Here no real money moves. Avoid using any personal data about the player for persuasion. Salvi et al. 2025 shows personal data increases persuasive power, which is a line to stay clear of in a public demo.
10. **Hide reasoning.** If chain-of-thought is used, keep it server-side and out of the voice stream. (MIT competition 2025, best integrative agent)

## Gaps and confidence

- **Confidence: high** on the core architecture claim (code decides price, LLM narrates). Three independent lines of work agree (CICERO, OG-Narrator, PABLO-ve), and the real-world failures (Chevy, Air Canada) are primary-sourced.
- **Medium** on transfer to voice and to human players. Most benchmarks are LLM vs LLM in text. Only the persuasion studies (Salvi, Anthropic) use humans. No study found on voice haggling or on Greek-language bargaining.
- **Medium** on exact numbers from the PNAS version of the MIT competition. The figures here come from the arXiv v2 preprint (July 2025). The PNAS paper (June 2026) may differ.
- **Not checked this session:** He et al. 2018 (cited secondhand), the exact Anthropic persuasiveness comparison with humans, and peer review status of PABLO-ve.
- **Gap:** no dedicated research found on "persuadable but not a pushover" tuning for entertainment agents. The rules above are inferred from negotiation research, not tested on players. Playtest with 3 to 5 people before the room vote and tune the step sizes.

## Sources

1. Bianchi et al., NegotiationArena, ICML 2024. https://arxiv.org/abs/2402.05863
2. Xia et al., Measuring Bargaining Abilities of LLMs (AmazonHistoryPrice, OG-Narrator), ACL Findings 2024. https://aclanthology.org/2024.findings-acl.213/
3. He et al., Decoupling Strategy and Generation in Negotiation Dialogues, EMNLP 2018. https://arxiv.org/abs/1808.09637
4. Meta FAIR, CICERO, Science, 22 Nov 2022. https://www.science.org/doi/10.1126/science.ade9097
5. Meta AI blog on CICERO, 22 Nov 2022 (vendor-published). https://ai.meta.com/blog/cicero-ai-negotiates-persuades-and-cooperates-with-people
6. Vaccaro et al., Advancing AI Negotiations, arXiv v2, July 2025. https://arxiv.org/abs/2503.06416
7. Same, PNAS, June 2026. https://www.pnas.org/doi/10.1073/pnas.2521774123
8. MIT Sloan, "The surprising power of warmth in AI negotiations", 10 Jun 2026. https://mitsloan.mit.edu/ideas-made-to-matter/surprising-power-warmth-ai-negotiations
9. Chatterjee et al., AgreeMate, Dec 2024. https://arxiv.org/abs/2412.18690
10. The Automated but Risky Game, 2025. https://arxiv.org/abs/2506.00073
11. Ríos et al., The Illusion of Rationality, Dec 2025. https://arxiv.org/abs/2512.09254
12. PABLO-ve, 2026 (author-hosted). https://www.yasserm.com/files/pablove.pdf
13. Durmus et al., Measuring the Persuasiveness of Language Models, Anthropic, 9 Apr 2024 (vendor-published). https://www.anthropic.com/news/measuring-model-persuasiveness
14. Salvi et al., On the conversational persuasiveness of GPT-4, Nature Human Behaviour, 19 May 2025. https://www.nature.com/articles/s41562-025-02194-6
15. Author correction to Salvi et al., 3 Sep 2026. https://www.nature.com/articles/s41562-026-02588-0
16. Hölbling et al., Meta-analysis of LLM persuasive power, Scientific Reports, 12 Dec 2025. https://www.nature.com/articles/s41598-025-30783-y
17. Sharma et al., Towards Understanding Sycophancy in Language Models, ICLR 2024. https://arxiv.org/abs/2310.13548
18. Business Insider, Chevy dealership chatbot, 18 Dec 2023. https://www.businessinsider.com/car-dealership-chevrolet-chatbot-chatgpt-pranks-chevy-2023-12
19. VentureBeat, "A Chevy for $1?", 19 Dec 2023. https://venturebeat.com/business/a-chevy-for-1-car-dealer-chatbots-show-perils-of-ai-for-customer-service
20. GM Authority, dealer chatbot $1 Tahoe, 18 Dec 2023. https://gmauthority.com/blog/2023/12/gm-dealer-chat-bot-agrees-to-sell-2024-chevy-tahoe-for-1/
21. Moffatt v. Air Canada, 2024 BCCRT 149, 14 Feb 2024 (primary decision). https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do
