# Winning a Room Vote With a Voice Game

## Bottom line
A people's choice vote rewards the demo the room *felt*, not the best code. Win it with one clear "wow" moment inside the first 90 seconds, a volunteer from the audience talking to a ridiculous Greek character, big readable visuals, high energy, and a recorded backup ready in a tab. Voice in a loud room is the biggest risk: use push-to-talk, a text fallback, and never trust the open laptop mic.

## Findings
1. **Show it working within ~90 seconds.** JetBrains judges: "show something working within about 90 seconds"; one "oh, this is possible now" moment beats a feature tour. If the demo runs long, cut scope.
2. **One main point, get there fast, pitch not walkthrough.** PostHog (50+ hackathon demos watched): pick one idea people remember, 1 to 2 sentences of context max, treat it like a pitch.
3. **Energy wins.** PostHog: "a great demo is often just a good one from someone with a lot of energy." Don't apologise ("sorry it's rough") before showing anything. Make the ending obvious so people know to clap.
4. **"You" framing and audience in the shoes of the user.** PostHog: "imagine you're..." ; JetBrains: "put the judge in the shoes of the user". For a vote, literally put an audience member at the mic.
5. **Hook first sentence.** Builder Base: the first sentence decides whether people lean in; lead with something human or surprising, not "we built an app".
6. **Make it fun and memorable, real content.** AngelHack lists "make it fun and memorable"; Devpost: realistic content beats placeholders (here: real Greek characters and situations, e.g. a yiayia, a periptero owner, a taxi driver).
7. **Single-choice votes reward popularity, and voters decide at the end.** Pultevent: people forget earlier demos; be the team they remember. A catchy team or game name helps (LivePoll: "Team Rubber Duck" beats "Project 7").
8. **End with something actionable.** PostHog: QR code or phone number on the last screen; the audience tries it instantly. A QR to the live link lets 30 phones play during voting.
9. **Always have a recorded backup.** AngelHack and Builder Base: record a clean run, keep it open locally, switch without panic; judges and crowds forgive graceful recovery.

## Voice demo failures and fixes
| Failure | Fix |
|---|---|
| Room noise triggers voice detection constantly (open-mic VAD fails in loud halls) | Push-to-talk / hold-to-speak button, not always-on listening (meetcody field guide) |
| Laptop speakers feed back into mic, agent interrupts itself | Headset or wired mic; or mute mic while the character talks; hardware echo cancellation if available |
| Mic permission prompt on the hosts' machine | Test the exact live link on a fresh browser beforehand; HTTPS required for mic; show the "Allow" step confidently |
| Speech misheard | Show live transcript on screen; add a typed-text fallback box |
| Latency (1 to 3 s typical) feels dead | Show a "thinking" animation or character reaction; use short replies; stream TTS |
| Wifi/API dies | Recorded video + local fallback responses |
| Audience can't hear the character | Ask hosts for speaker/HDMI audio; also show subtitles big |
Sources: meetcody.ai field guide, Seeed Studio wiki (hardware AEC, avoid omni mics above 75 dB), Brilo AI help (headset, lower gain, test with noise).

## What to do (5-minute script shape)
- **0:00 to 0:20 Hook.** One funny line in Greek about a relatable situation ("Have you ever tried to convince your yiayia you already ate?"). Game name on screen.
- **0:20 to 0:40 Rules in one sentence.** "You have 60 seconds to talk this character into X."
- **0:40 to 2:30 Live play by a teammate**, one full win: character reacts visually, persuasion meter moves, big payoff moment.
- **2:30 to 4:00 Audience volunteer** (or room shouts lines while teammate speaks them) against a second ridiculous character. This is the vote-winning moment.
- **4:00 to 4:40** One line on how it works (voice in, AI character, scoring) and a QR code to play now.
- **4:40 to 5:00 Clear ending line + name repeat** ("Remember: [Game name]. Scan, play, vote.").
Prep: rehearse on the hosts' setup if allowed, bookmark the link, zoom 125 to 150%, backup video in a tab, text fallback ready, one named presenter.

## Sources
- JetBrains Blog, "How to Win a Hackathon: Notes From the Judging Table", 2026-06: https://blog.jetbrains.com/ai/2026/06/how-to-win-a-hackathon-notes-from-the-judging-table/
- PostHog, "24 tips for giving S-tier demos", 2026-05-28: https://posthog.com/newsletter/how-to-demo
- AngelHack, "10 Hackathon Demo Tips", 2026-08-25 (vendor/organiser): https://angelhack.com/blog/10-tips-to-help-you-rock-your-next-hackathon-demo/
- AngelHack, "5 Steps From an Idea to a Great Demo", 2026-09-08: https://angelhack.com/blog/5-steps-from-idea-to-hackathon-winning-app/
- Builder Base, "Crafting a Demo That Lands", undated: https://intercom.help/builderbase/en/articles/14836128-builder-s-guide-ch-14-crafting-a-demo-that-lands
- Devpost, "6 Tips for making a winning hackathon demo video", undated: https://info.devpost.com/blog/6-tips-for-making-a-hackathon-demo-video
- Pultevent, "Hackathon Audience Voting", undated (vendor): https://pultevent.ru/en/hackathon-audience-voting
- DEV/LivePoll, "Run a People's Choice Vote", 2026-11-06 (vendor): https://dev.to/livepoll/run-a-peoples-choice-vote-at-your-hackathon-demo-night-free-one-qr-code-for-every-round-4bkh
- Meetcody, "How Live AI Agent Experiences Actually Work", 2026-08-26 (vendor): https://meetcody.ai/blog/live-ai-agent-experiences-field-guide/
- Seeed Studio wiki, conversational voice AI, undated (vendor): https://wiki.seeedstudio.com/solutions/conversational-voice-ai/
- Brilo AI, reduce background noise during demos, 2026-03-26 (vendor): https://learn.brilo.ai/en/articles/14286087-how-can-i-reduce-background-noise-during-demos
