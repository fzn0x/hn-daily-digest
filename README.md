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

Top 10 of 49 stories so far, last updated 2026-12-23 10:05 UTC. **55** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/) <sub>mistral.ai</sub> | 1498 | [308](https://news.ycombinator.com/item?id=51008586) |
| 2 | [Starship Caught](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) <sub>space.com</sub> | 1497 | [779](https://news.ycombinator.com/item?id=51012156) |
| 3 | [Tell HN: Upvote interesting stories on /newest](https://news.ycombinator.com/item?id=51008888) <sub>news.ycombinator.com</sub> | 830 | [94](https://news.ycombinator.com/item?id=51008888) |
| 4 | [Linux on Apple Silicon M1-M6](https://aurorasilicon.org/) <sub>aurorasilicon.org</sub> | 748 | [630](https://news.ycombinator.com/item?id=51006486) |
| 5 | [Clint Eastwood has died](https://www.nytimes.com/2026/12/22/movies/clint-eastwood-dead.html) <sub>nytimes.com</sub> | 711 | [158](https://news.ycombinator.com/item?id=51017091) |
| 6 | [Cloudflare's Responsible AI page stops saying they don't train LLMs on your data](https://news.ycombinator.com/item?id=51016411) <sub>news.ycombinator.com</sub> | 516 | [55](https://news.ycombinator.com/item?id=51016411) |
| 7 | [The Blood programming language](https://github.com/anomalyco/blood) <sub>github.com</sub> | 490 | [249](https://news.ycombinator.com/item?id=51013015) |
| 8 | [Endometriosis: A cancer-like phenomenon](https://www.intechopen.com/chapters/1241764) <sub>intechopen.com</sub> | 489 | [164](https://news.ycombinator.com/item?id=51006911) |
| 9 | [Verified ZDR](https://openrouter.ai/blog/announcements/verified-zdr/) <sub>openrouter.ai</sub> | 480 | [212](https://news.ycombinator.com/item?id=51012951) |
| 10 | [Bosch launches official heat pump APIs for local and remote access](https://developer.bosch-homecomfortgroup.com/) <sub>developer.bosch-homecomfortgroup.com</sub> | 468 | [245](https://news.ycombinator.com/item?id=51005157) |
<!-- digest:end -->
