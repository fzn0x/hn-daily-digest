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

Top 10 of 51 stories so far, last updated 2026-12-16 17:21 UTC. **48** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g) <sub>github.com</sub> | 2434 | [1215](https://news.ycombinator.com/item?id=50906571) |
| 2 | [OpenPilot 1.0](https://blog.comma.ai/openpilot1.0/) <sub>blog.comma.ai</sub> | 1049 | [391](https://news.ycombinator.com/item?id=50909348) |
| 3 | [Rtings discovers TV firmware mentioning their name, used to cheat during testing \[video\]](https://www.youtube.com/watch?v=1Lka-hNXP74) <sub>youtube.com</sub> | 937 | [291](https://news.ycombinator.com/item?id=50912948) |
| 4 | [We call upon Congress to protect open source and open-weight A.I.](https://openintelligence.foundation/protect-open-models/) <sub>openintelligence.foundation</sub> | 605 | [235](https://news.ycombinator.com/item?id=50913048) |
| 5 | [I figured out how to handle cell phones in my classroom](https://jaywamsted.substack.com/p/i-dont-want-to-brag-but-i-solved) <sub>jaywamsted.substack.com</sub> | 579 | [430](https://news.ycombinator.com/item?id=50915069) |
| 6 | [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) <sub>blog.google</sub> | 560 | [165](https://news.ycombinator.com/item?id=50911482) |
| 7 | [AI attack tools are making margin calls on tech debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) <sub>krebsonsecurity.com</sub> | 407 | [249](https://news.ycombinator.com/item?id=50914441) |
| 8 | [Privacy and Security Notice: Health100 Personal Health Records Privacy Policy](https://www.health100.com/phr_privacy_policy) <sub>health100.com</sub> | 396 | [112](https://news.ycombinator.com/item?id=50910525) |
| 9 | [Go Contributions in the LLM Era](https://go.dev/blog/llm-era) <sub>go.dev</sub> | 381 | [134](https://news.ycombinator.com/item?id=50905666) |
| 10 | [Volumetric clouds in WebGL 2, rendered in real time in the browser](https://cloud-lab-lovis.vercel.app) <sub>cloud-lab-lovis.vercel.app</sub> | 351 | [72](https://news.ycombinator.com/item?id=50917360) |
<!-- digest:end -->
