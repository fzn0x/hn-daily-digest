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
### Latest: [2026-12-28](archive/2026/12/2026-12-28.md)

Top 10 of 80 stories so far, last updated 2026-12-28 22:38 UTC. **60** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) <sub>twitter.com</sub> | 2753 | [736](https://news.ycombinator.com/item?id=51080837) |
| 2 | [Anthropic is stealing researchers' work and banning their accounts?](https://twitter.com/centendwiz/status/2137249654743941211) <sub>twitter.com</sub> | 1662 | [504](https://news.ycombinator.com/item?id=51086611) |
| 3 | [Pulling up the ladder, locking down the future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) <sub>joshstrange.com</sub> | 1518 | [630](https://news.ycombinator.com/item?id=51074546) |
| 4 | [US launches airstrikes on Cuba](https://apnews.com/article/cuba-us-attack-31f06da8fbbb543007301cf1b18bf8d1) <sub>apnews.com</sub> | 766 | [1820](https://news.ycombinator.com/item?id=51083354) |
| 5 | [I'm Exhausted](https://news.ycombinator.com/item?id=51083345) <sub>news.ycombinator.com</sub> | 707 | [300](https://news.ycombinator.com/item?id=51083345) |
| 6 | [New Collision Attacks on SHA-512](https://eprint.iacr.org/2026/3595) <sub>eprint.iacr.org</sub> | 621 | [187](https://news.ycombinator.com/item?id=51072633) |
| 7 | [Filling arbitrary shapes with non-overlapping procedural floral patterns](https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/) <sub>media.mit.edu</sub> | 592 | [46](https://news.ycombinator.com/item?id=51065904) |
| 8 | [Time to DeClaude](https://de-claude.net/) <sub>de-claude.net</sub> | 588 | [109](https://news.ycombinator.com/item?id=51093837) |
| 9 | [JSON Huang: an algorithm for parsing JSON on GPUs](http://chunkofcoal.com/posts/gpu-json/) <sub>chunkofcoal.com</sub> | 586 | [103](https://news.ycombinator.com/item?id=51075712) |
| 10 | [M4 Max on Linux: up to 2.8× the battery life](https://axxzywastaken.github.io/aurora-feed/) <sub>axxzywastaken.github.io</sub> | 555 | [284](https://news.ycombinator.com/item?id=51080048) |
<!-- digest:end -->
