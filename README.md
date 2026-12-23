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
### Latest: [2026-12-23](archive/2026/12/2026-12-23.md)

Top 10 of 72 stories so far, last updated 2026-12-23 19:01 UTC. **55** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Tell HN: Claude Is Stopping My Everything](https://news.ycombinator.com/item?id=51019938) <sub>news.ycombinator.com</sub> | 1509 | [652](https://news.ycombinator.com/item?id=51019938) |
| 2 | [Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/) <sub>mistral.ai</sub> | 1498 | [308](https://news.ycombinator.com/item?id=51008586) |
| 3 | [Starship Caught](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) <sub>space.com</sub> | 1497 | [779](https://news.ycombinator.com/item?id=51012156) |
| 4 | [Tell HN: Upvote interesting stories on /newest](https://news.ycombinator.com/item?id=51008888) <sub>news.ycombinator.com</sub> | 830 | [94](https://news.ycombinator.com/item?id=51008888) |
| 5 | [Cloudflare's Responsible AI page stops saying they don't train LLMs on your data](https://news.ycombinator.com/item?id=51016411) <sub>news.ycombinator.com</sub> | 787 | [99](https://news.ycombinator.com/item?id=51016411) |
| 6 | [Linux on Apple Silicon M1-M6](https://aurorasilicon.org/) <sub>aurorasilicon.org</sub> | 748 | [630](https://news.ycombinator.com/item?id=51006486) |
| 7 | [Clint Eastwood has died](https://www.nytimes.com/2026/12/22/movies/clint-eastwood-dead.html) <sub>nytimes.com</sub> | 711 | [158](https://news.ycombinator.com/item?id=51017091) |
| 8 | [Claude 5.6 kills guaranteed JSON outputs and bills you when it fails](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) <sub>notebookcheck.net</sub> | 521 | [155](https://news.ycombinator.com/item?id=51022703) |
| 9 | [The Blood programming language](https://github.com/anomalyco/blood) <sub>github.com</sub> | 490 | [249](https://news.ycombinator.com/item?id=51013015) |
| 10 | [Endometriosis: A cancer-like phenomenon](https://www.intechopen.com/chapters/1241764) <sub>intechopen.com</sub> | 489 | [164](https://news.ycombinator.com/item?id=51006911) |
<!-- digest:end -->
