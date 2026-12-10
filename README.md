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
### Latest: [2026-12-10](archive/2026/12/2026-12-10.md)

Top 10 of 30 stories so far, last updated 2026-12-10 09:43 UTC. **42** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [The internet needs new locks. Don't let NSA pick them](https://soghoian.net/blog/internet-needs-new-locks/) <sub>soghoian.net</sub> | 1070 | [419](https://news.ycombinator.com/item?id=50826306) |
| 2 | [Dario Amodei approved torrenting 5M books from LibGen, lawsuit filings say](https://twitter.com/i/trending/2130681329087906197) <sub>twitter.com</sub> | 959 | [526](https://news.ycombinator.com/item?id=50826766) |
| 3 | [After Oakland installed classroom air purifiers, kids missed less school](https://oaklandside.org/2026/12/04/after-oakland-installed-classroom-air-purifiers-kids-missed-less-school/) <sub>oaklandside.org</sub> | 594 | [281](https://news.ycombinator.com/item?id=50828982) |
| 4 | [LibreOffice downloads and donations surge as Europe grows wary of US tech](https://www.theregister.com/software/2026/12/08/libreoffice-downloads-and-donations-surge-as-europe-grows-wary-of-us-tech/5315394) <sub>theregister.com</sub> | 565 | [220](https://news.ycombinator.com/item?id=50827884) |
| 5 | [Theta – A foundation model trained on neural network weights directly](https://weightspacelabs.ai/theta/) <sub>weightspacelabs.ai</sub> | 551 | [178](https://news.ycombinator.com/item?id=50823377) |
| 6 | [Olo – A whole desktop for Linux, in the spirit of BeOS](https://olo-desktop.com/) <sub>olo-desktop.com</sub> | 423 | [203](https://news.ycombinator.com/item?id=50829167) |
| 7 | [Ask HN: What are the best resources/examples for writing well?](https://news.ycombinator.com/item?id=50820868) <sub>news.ycombinator.com</sub> | 364 | [227](https://news.ycombinator.com/item?id=50820868) |
| 8 | [A bill to provide for federal oversight of frontier AI \[pdf\]](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) <sub>sarajacobs.house.gov</sub> | 330 | [221](https://news.ycombinator.com/item?id=50833479) |
| 9 | [.NET Framework flaw lets unauthenticated attackers run code](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) <sub>radar.cloudflare.com</sub> | 241 | [97](https://news.ycombinator.com/item?id=50828804) |
| 10 | [GPUI Has Its Own Repository](https://zed.dev/blog/gpui-own-repository) <sub>zed.dev</sub> | 239 | [70](https://news.ycombinator.com/item?id=50827147) |
<!-- digest:end -->
