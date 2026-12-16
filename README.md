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
### Latest: [2026-12-16](archive/2026/12/2026-12-16.md)

Top 10 of 30 stories so far, last updated 2026-12-16 06:01 UTC. **48** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g) <sub>github.com</sub> | 1988 | [1028](https://news.ycombinator.com/item?id=50906571) |
| 2 | [OpenPilot 1.0](https://blog.comma.ai/openpilot1.0/) <sub>blog.comma.ai</sub> | 734 | [277](https://news.ycombinator.com/item?id=50909348) |
| 3 | [We call upon Congress to protect open source and open-weight A.I.](https://openintelligence.foundation/protect-open-models/) <sub>openintelligence.foundation</sub> | 605 | [235](https://news.ycombinator.com/item?id=50913048) |
| 4 | [Rtings discovers TV firmware mentioning their name, used to cheat during testing \[video\]](https://www.youtube.com/watch?v=1Lka-hNXP74) <sub>youtube.com</sub> | 439 | [92](https://news.ycombinator.com/item?id=50912948) |
| 5 | [Go Contributions in the LLM Era](https://go.dev/blog/llm-era) <sub>go.dev</sub> | 381 | [134](https://news.ycombinator.com/item?id=50905666) |
| 6 | [Privacy and Security Notice: Health100 Personal Health Records Privacy Policy](https://www.health100.com/phr_privacy_policy) <sub>health100.com</sub> | 358 | [102](https://news.ycombinator.com/item?id=50910525) |
| 7 | [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) <sub>blog.google</sub> | 324 | [94](https://news.ycombinator.com/item?id=50911482) |
| 8 | [Ask HN: Are you using your co-workers vibecoded tools?](https://news.ycombinator.com/item?id=50908326) <sub>news.ycombinator.com</sub> | 298 | [251](https://news.ycombinator.com/item?id=50908326) |
| 9 | [ZRuby: A Ruby Implementation in Zig](https://github.com/tenderlove/zruby) <sub>github.com</sub> | 230 | [41](https://news.ycombinator.com/item?id=50906148) |
| 10 | [The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB](https://jo3-l.dev/posts/chonky-sdk/) <sub>jo3-l.dev</sub> | 188 | [113](https://news.ycombinator.com/item?id=50906767) |
<!-- digest:end -->
