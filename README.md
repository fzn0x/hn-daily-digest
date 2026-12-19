# hn-daily-digest

A daily archive of the [Hacker News](https://news.ycombinator.com) front page.

Every 3 hours a GitHub Actions job takes a snapshot of the front page and merges it into that day's archive. Stories that have dropped off are kept, and stories still on the page get fresh points and comment counts. By the end of the day the archive holds every story that reached the front page:

- `archive/YYYY/MM/YYYY-MM-DD.md`: a readable table of the day's stories, sorted by points
- `archive/YYYY/MM/YYYY-MM-DD.json`: the same data, ready for analysis

It uses the public [Algolia HN API](https://hn.algolia.com/api), falls back to the [official Firebase API](https://github.com/HackerNews/API), and has no dependencies beyond the Python standard library.

## Run it locally

```sh
python scripts/digest.py
```

<!-- digest:start -->
### Latest: [2026-12-19](archive/2026/12/2026-12-19.md)

Top 10 of 72 stories so far, last updated 2026-12-19 21:23 UTC. **51** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Anthropic is becoming one of the greatest threats to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497) <sub>twitter.com</sub> | 1550 | [605](https://news.ycombinator.com/item?id=50965083) |
| 2 | [Anna's Archive Torrent Swarm Triage](https://project-elyx.github.io/ATor/) <sub>project-elyx.github.io</sub> | 1371 | [356](https://news.ycombinator.com/item?id=50955002) |
| 3 | [MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc) <sub>github.com</sub> | 1344 | [359](https://news.ycombinator.com/item?id=50966598) |
| 4 | [Wix refunded my com domain transfer, locked my account, and now claims ownership](https://news.ycombinator.com/item?id=50962809) <sub>news.ycombinator.com</sub> | 968 | [291](https://news.ycombinator.com/item?id=50962809) |
| 5 | [Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) <sub>blog.google</sub> | 776 | [630](https://news.ycombinator.com/item?id=50953587) |
| 6 | [Anthropic's Rattle Language](https://github.com/anthropics/rattle) <sub>github.com</sub> | 755 | [418](https://news.ycombinator.com/item?id=50953345) |
| 7 | [Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer) <sub>dev.meta.ai</sub> | 733 | [219](https://news.ycombinator.com/item?id=50957517) |
| 8 | [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) <sub>anthropic.com</sub> | 712 | [741](https://news.ycombinator.com/item?id=50960304) |
| 9 | [GTA VI Now Playable at 30 FPS on Linux](https://portwatch-vi.xyz/) <sub>portwatch-vi.xyz</sub> | 631 | [567](https://news.ycombinator.com/item?id=50957790) |
| 10 | [Tell HN: Opus 5.5 refuses to work on any "biology-adjacent" code](https://news.ycombinator.com/item?id=50968353) <sub>news.ycombinator.com</sub> | 590 | [220](https://news.ycombinator.com/item?id=50968353) |
<!-- digest:end -->
