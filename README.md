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

Top 10 of 52 stories so far, last updated 2026-12-28 11:34 UTC. **60** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) <sub>twitter.com</sub> | 1587 | [451](https://news.ycombinator.com/item?id=51080837) |
| 2 | [Pulling up the ladder, locking down the future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) <sub>joshstrange.com</sub> | 1518 | [630](https://news.ycombinator.com/item?id=51074546) |
| 3 | [I'm Exhausted](https://news.ycombinator.com/item?id=51083345) <sub>news.ycombinator.com</sub> | 707 | [300](https://news.ycombinator.com/item?id=51083345) |
| 4 | [New Collision Attacks on SHA-512](https://eprint.iacr.org/2026/3595) <sub>eprint.iacr.org</sub> | 621 | [187](https://news.ycombinator.com/item?id=51072633) |
| 5 | [Filling arbitrary shapes with non-overlapping procedural floral patterns](https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/) <sub>media.mit.edu</sub> | 592 | [46](https://news.ycombinator.com/item?id=51065904) |
| 6 | [JSON Huang: an algorithm for parsing JSON on GPUs](http://chunkofcoal.com/posts/gpu-json/) <sub>chunkofcoal.com</sub> | 586 | [103](https://news.ycombinator.com/item?id=51075712) |
| 7 | [M4 Max on Linux: up to 2.8× the battery life](https://axxzywastaken.github.io/aurora-feed/) <sub>axxzywastaken.github.io</sub> | 555 | [284](https://news.ycombinator.com/item?id=51080048) |
| 8 | [Asahi Linux Progress Linux 7.4](https://asahilinux.org/2026/12/progress-report-7-4/) <sub>asahilinux.org</sub> | 525 | [207](https://news.ycombinator.com/item?id=51072336) |
| 9 | [Japan's word of the year is 'gyurareru', a term for losing your job to AI](https://www.nippon.com/en/articles/-/58275) <sub>nippon.com</sub> | 510 | [249](https://news.ycombinator.com/item?id=51072023) |
| 10 | [Writing Leads to Thinking](https://www.historians.org/perspectives-article/how-writing-leads-to-thinking-february-2010/) <sub>historians.org</sub> | 463 | [109](https://news.ycombinator.com/item?id=51081074) |
<!-- digest:end -->
