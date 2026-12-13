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
### Latest: [2026-12-13](archive/2026/12/2026-12-13.md)

Top 10 of 30 stories so far, last updated 2026-12-13 06:01 UTC. **45** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [How Diplomats See the World](https://asteriskmag.com/issues/15/how-diplomats-see-the-world) <sub>asteriskmag.com</sub> | 713 | [178](https://news.ycombinator.com/item?id=50861500) |
| 2 | [The abc conjecture \[pdf\]](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) <sub>github.com</sub> | 526 | [495](https://news.ycombinator.com/item?id=50867875) |
| 3 | [I found re-used images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) <sub>science.caseyhandmer.com</sub> | 446 | [205](https://news.ycombinator.com/item?id=50870018) |
| 4 | [Ask HN: What are your favorite niche books?](https://news.ycombinator.com/item?id=50865757) <sub>news.ycombinator.com</sub> | 325 | [394](https://news.ycombinator.com/item?id=50865757) |
| 5 | [TableTop-Beamer: Atmospheric projection mapping for tabletop board games](https://github.com/McFredward/TableTop-Beamer) <sub>github.com</sub> | 317 | [62](https://news.ycombinator.com/item?id=50867196) |
| 6 | [MediaTek AP driver: WPA2/WPA3 auth bypass, SAE key recovery, pre-auth DoS, more](https://www.openwall.com/lists/oss-security/2026/12/12/5) <sub>openwall.com</sub> | 315 | [91](https://news.ycombinator.com/item?id=50867581) |
| 7 | [OpenAI's proof of the Extended Riemann Hypothesis passes lean checks](https://math.mit.edu/~drew/erh/) <sub>math.mit.edu</sub> | 290 | [151](https://news.ycombinator.com/item?id=50870672) |
| 8 | [Cat Petting Simulator](https://pet-the-cat.pages.dev/) <sub>pet-the-cat.pages.dev</sub> | 218 | [77](https://news.ycombinator.com/item?id=50869171) |
| 9 | [Critical security update in Home Assistant 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) <sub>home-assistant.io</sub> | 206 | [146](https://news.ycombinator.com/item?id=50867211) |
| 10 | [Acorn Computers co-founder Chris Curry dies aged 80](https://www.bbc.co.uk/news/articles/cw62p1pevy79o) <sub>bbc.co.uk</sub> | 191 | [42](https://news.ycombinator.com/item?id=50861722) |
<!-- digest:end -->
