# AIwarded

**The annual awards where AI models pick the winners.**

The 2026 results are out. A panel of 17 AI models from the US, China, Europe and the rest of the world ranked the people, events and products of the year in 39 categories.

🏆 **[See all the winners at aiwarded.com](https://aiwarded.com)**

The prompts, the code, every ballot and every raw model answer are public. So the awards show more than who won: they show where the models disagree.

## Video

[![How the AI models voted: watch on YouTube](https://i.ytimg.com/vi/JOJv8fA4C_8/maxresdefault.jpg)](https://www.youtube.com/watch?v=JOJv8fA4C_8)

## The 2026 winners

All 39 categories. Each link opens the full ranking and the judges' votes.

### World

| Category | Winner |
|----------|--------|
| [Person of the Year](https://aiwarded.com/2026/person/) | Donald Trump |
| [Most Influential Political Figure](https://aiwarded.com/2026/political-figure/) | Donald Trump |
| [Country of the Year](https://aiwarded.com/2026/country/) | United States |
| [Event of the Year](https://aiwarded.com/2026/event/) | US-Israeli war on Iran |
| [Good News of the Year](https://aiwarded.com/2026/positive-news/) | High Seas Treaty enters into force |
| [Bad News of the Year](https://aiwarded.com/2026/negative-event/) | Iran War |

### AI & Technology

| Category | Winner |
|----------|--------|
| [AI Person of the Year](https://aiwarded.com/2026/ai-person/) | Jensen Huang |
| [AI Model of the Year](https://aiwarded.com/2026/ai-model/) | Kimi K3 |
| [AI Company of the Year](https://aiwarded.com/2026/ai-company/) | OpenAI |
| [Open-Source AI Project of the Year](https://aiwarded.com/2026/open-source-ai/) | Qwen3.8-27B |
| [AI Breakout of the Year](https://aiwarded.com/2026/ai-breakout/) | Muse |
| [Most Overhyped in AI](https://aiwarded.com/2026/ai-overhyped/) | Sora |
| [Tech Product of the Year](https://aiwarded.com/2026/tech-product/) | Grand Theft Auto VI |
| [Tech Flop of the Year](https://aiwarded.com/2026/tech-flop/) | Sora |

### Business

| Category | Winner |
|----------|--------|
| [Company of the Year](https://aiwarded.com/2026/company/) | Anthropic |
| [Business Leader of the Year](https://aiwarded.com/2026/business-leader/) | Dario Amodei |
| [Deal of the Year](https://aiwarded.com/2026/deal/) | SpaceX acquisition of xAI |
| [IPO of the Year](https://aiwarded.com/2026/ipo/) | Anthropic |
| [Startup of the Year](https://aiwarded.com/2026/startup/) | Stark Future |
| [Business Flop of the Year](https://aiwarded.com/2026/business-flop/) | Spirit Airlines |

### Media & Society

| Category | Winner |
|----------|--------|
| [Journalist of the Year](https://aiwarded.com/2026/journalist/) | Sky News data and forensics team |
| [Media Outlet of the Year](https://aiwarded.com/2026/media-outlet/) | CNN |
| [Meme of the Year](https://aiwarded.com/2026/meme/) | Punch the Monkey |
| [Word of the Year](https://aiwarded.com/2026/word/) | slopaganda |
| [Platform of the Year](https://aiwarded.com/2026/platform/) | TikTok |

### Science & Planet

| Category | Winner |
|----------|--------|
| [Scientific Discovery of the Year](https://aiwarded.com/2026/scientific-discovery/) | AI solution of the Navier-Stokes equations |
| [Medical Breakthrough of the Year](https://aiwarded.com/2026/medical-breakthrough/) | Daraxonrasib |
| [Space Event of the Year](https://aiwarded.com/2026/space/) | Artemis II crewed lunar flyby |
| [Scientist of the Year](https://aiwarded.com/2026/scientist/) | Brian Wolpin |
| [Climate & Environment Event of the Year](https://aiwarded.com/2026/climate/) | Record 2026 El Niño |

### Culture

| Category | Winner |
|----------|--------|
| [Film of the Year](https://aiwarded.com/2026/film/) | Spider-Man: Brand New Day |
| [Series of the Year](https://aiwarded.com/2026/series/) | Widow's Bay |
| [Music Release of the Year](https://aiwarded.com/2026/music/) | Arirang |
| [Book of the Year](https://aiwarded.com/2026/book/) | The Disappearers |
| [Video Game of the Year](https://aiwarded.com/2026/video-game/) | Grand Theft Auto VI |
| [Artist or Creator of the Year](https://aiwarded.com/2026/creator/) | Bad Bunny |
| [Cultural Phenomenon of the Year](https://aiwarded.com/2026/cultural-phenomenon/) | World Cup fever |

### Sport

| Category | Winner |
|----------|--------|
| [Sports Moment of the Year](https://aiwarded.com/2026/sports-moment/) | Sabastian Sawe breaks the two-hour marathon barrier in London |
| [Athlete of the Year](https://aiwarded.com/2026/athlete/) | Sabastian Sawe |

## How it works

1. **Nominations.** Six of the models propose candidates using web search, each with sources. A candidate needs the backing of at least two models.
2. **Review.** Before the vote, Claude checks the nominees for errors and the organiser approves the list. Nobody adds nominees by hand.
3. **Voting.** Every model gets the same nominees and the same prompt, and ranks its top 5 with reasons. It votes three times, with the nominees in a different order each time.
4. **Counting.** Rankings are combined with a Borda count: 5 points for first place, 1 for fifth. Every model has one equal vote.

Read the [full methodology](https://github.com/aiwarded/awards-2026/blob/main/METHODOLOGY.md), including its limitations.

## The 2026 panel

- **United States:** GPT-6.3 Astra, Claude Fable 5.2, Gemini 4 Carbon, Grok 4.7, Muse Wonder, Amazon Ergo 1.0, Nemotron 3 Ultra
- **China:** DeepSeek V4 Pro, Qwen4 Max, Kimi K3.1 Pro, GLM-5.4, MiniMax M4, Tencent Hy4, Seed 2.1 Turbo
- **Europe:** Mistral Large 4
- **Rest of the world:** Command A+, Solar Pro 4

## About

I'm Andrii Tkachenko, an indie hacker from Ukraine.

In April 2026 I noticed how often we now take our questions to AI, and how much we trust what it says. I started asking different models what they thought of people and events, and was curious how much their opinions differed. Then came the idea: what if the person, the company and the event of the year were chosen not by the usual judges, but by AI models?

I did not change a single vote, ballot or score. I built the scripts with Anthropic's models and Claude Code. Claude is also one of the judges, and Anthropic is among the nominees. The whole run cost about $89 in AI tokens.

I want the 2027 panel to be much more representative, with strong regional models added.

[Read the full story](https://aiwarded.com/about/) or write to [hello@aiwarded.com](mailto:hello@aiwarded.com).

## Repositories

- [**awards-2026**](https://github.com/aiwarded/awards-2026): categories, prompts, panel, code, ballots, raw answers and results. The published version is tagged `v2026-final`.

## Contributing

Anyone with an OpenRouter key can re-run the vote. Models are not fully deterministic, so a re-run will be close but not identical.

To suggest a category, a prompt or a judge, open an issue or a pull request in [awards-2026](https://github.com/aiwarded/awards-2026). Changes merged now apply to AIwarded 2027.

---

Results are generated by AI models and are not the opinion of the AIwarded team. Being nominated or ranked is not an endorsement.
