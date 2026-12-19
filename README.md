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

Top 10 of 30 stories so far, last updated 2026-12-19 05:15 UTC. **51** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Anna's Archive Torrent Swarm Triage](https://project-elyx.github.io/ATor/) <sub>project-elyx.github.io</sub> | 981 | [291](https://news.ycombinator.com/item?id=50955002) |
| 2 | [Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) <sub>blog.google</sub> | 644 | [533](https://news.ycombinator.com/item?id=50953587) |
| 3 | [Anthropic's Rattle Language](https://github.com/anthropics/rattle) <sub>github.com</sub> | 611 | [371](https://news.ycombinator.com/item?id=50953345) |
| 4 | [Lies, damned lies, and AI benchmarks](https://hamel.dev/blog/posts/benchmarks/) <sub>hamel.dev</sub> | 512 | [179](https://news.ycombinator.com/item?id=50948647) |
| 5 | [GPT‑Live‑1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2/) <sub>openai.com</sub> | 421 | [191](https://news.ycombinator.com/item?id=50953208) |
| 6 | [Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer) <sub>dev.meta.ai</sub> | 417 | [130](https://news.ycombinator.com/item?id=50957517) |
| 7 | [British tax agency was hacked and never told 8.5M people their data was stolen](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) <sub>therecord.media</sub> | 412 | [78](https://news.ycombinator.com/item?id=50955223) |
| 8 | [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) <sub>modulovalue.com</sub> | 382 | [91](https://news.ycombinator.com/item?id=50958822) |
| 9 | [GTA VI Now Playable at 30 FPS on Linux](https://portwatch-vi.xyz/) <sub>portwatch-vi.xyz</sub> | 305 | [283](https://news.ycombinator.com/item?id=50957790) |
| 10 | [New versions of CockroachDB are going to be closed source](https://www.cockroachlabs.com/blog/source-code-protection/) <sub>cockroachlabs.com</sub> | 277 | [181](https://news.ycombinator.com/item?id=50957123) |
<!-- digest:end -->
