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
### Latest: [2027-01-01](archive/2027/01/2027-01-01.md)

Top 10 of 29 stories so far, last updated 2027-01-01 06:56 UTC. **64** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Grok 5](https://spacexsi.com/news/grok-5) <sub>spacexsi.com</sub> | 896 | [637](https://news.ycombinator.com/item?id=51138528) |
| 2 | [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) <sub>github.com</sub> | 814 | [601](https://news.ycombinator.com/item?id=51134890) |
| 3 | [River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base) <sub>river.ai</sub> | 774 | [186](https://news.ycombinator.com/item?id=51136885) |
| 4 | [Tell HN: Opus 5.5 is aggressively checking licenses](https://news.ycombinator.com/item?id=51139671) <sub>news.ycombinator.com</sub> | 466 | [344](https://news.ycombinator.com/item?id=51139671) |
| 5 | [Ask HN: Good alternatives to Claude?](https://news.ycombinator.com/item?id=51139409) <sub>news.ycombinator.com</sub> | 274 | [167](https://news.ycombinator.com/item?id=51139409) |
| 6 | [The Last Shelf – A Project to Decentralize Anna's Archive](https://thelastshelf.org/) <sub>thelastshelf.org</sub> | 239 | [45](https://news.ycombinator.com/item?id=51137492) |
| 7 | [Honest errors or fraud? AI audits of scientific papers raise host of questions](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) <sub>science.org</sub> | 177 | [126](https://news.ycombinator.com/item?id=51139415) |
| 8 | [Home Assistant, beyond the light switch](https://dr-knz.net/ha/) <sub>dr-knz.net</sub> | 152 | [82](https://news.ycombinator.com/item?id=51133521) |
| 9 | [Open Problems in History](https://historyproblems.com/about) <sub>historyproblems.com</sub> | 147 | [44](https://news.ycombinator.com/item?id=51139625) |
| 10 | [Nice Plaintext Formats](https://aartaka.me/plaintext-formats.html) <sub>aartaka.me</sub> | 111 | [61](https://news.ycombinator.com/item?id=51104900) |
<!-- digest:end -->
