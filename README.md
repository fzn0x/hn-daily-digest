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
### Latest: [2026-12-03](archive/2026/12/2026-12-03.md)

Top 10 of 30 stories so far, last updated 2026-12-03 17:20 UTC. **35** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [NSA advises immediate transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) <sub>nsa.gov</sub> | 2601 | [1237](https://news.ycombinator.com/item?id=50730738) |
| 2 | [I wish we’d stop talking about how we’re going to cure cancer](https://www.science.org/content/blog-post/stop-it-just-stop-it) <sub>science.org</sub> | 1024 | [567](https://news.ycombinator.com/item?id=50744748) |
| 3 | [Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) <sub>lists.zx2c4.com</sub> | 956 | [216](https://news.ycombinator.com/item?id=50736464) |
| 4 | [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) <sub>blog.cloudflare.com</sub> | 500 | [234](https://news.ycombinator.com/item?id=50744609) |
| 5 | [Anatomy of an AI Kill Chain](https://ai-killchain.airwars.org) <sub>ai-killchain.airwars.org</sub> | 454 | [322](https://news.ycombinator.com/item?id=50742477) |
| 6 | [Bayer's 'Feed a Bee' campaign was used to fight bee protections](https://www.grilled.media/feed-a-bee/) <sub>grilled.media</sub> | 322 | [97](https://news.ycombinator.com/item?id=50746447) |
| 7 | [After a year of tinkering, my factory is finally running smoothly](https://twitter.com/Steve_Yegge/status/2127977854944288923) <sub>twitter.com</sub> | 309 | [380](https://news.ycombinator.com/item?id=50736864) |
| 8 | [Workers' share of economic pie has slid to less than 50%](https://www.wsj.com/economy/jobs/american-workers-gross-domestic-income-73176236) <sub>wsj.com</sub> | 306 | [263](https://news.ycombinator.com/item?id=50745275) |
| 9 | [The Michigan Left is a clever highway fix for cutting left-turn crashes](https://www.jalopnik.com/2329199/highway-michigan-left-turn-crashes-median-u-turn/) <sub>jalopnik.com</sub> | 277 | [330](https://news.ycombinator.com/item?id=50719276) |
| 10 | [The E-ink Computing Challenge](https://riddle.press/the-e-ink-computing-challenge/) <sub>riddle.press</sub> | 249 | [134](https://news.ycombinator.com/item?id=50705804) |
<!-- digest:end -->
