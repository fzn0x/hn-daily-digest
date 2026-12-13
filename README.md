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

Top 10 of 58 stories so far, last updated 2026-12-13 21:44 UTC. **45** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [How Diplomats See the World](https://asteriskmag.com/issues/15/how-diplomats-see-the-world) <sub>asteriskmag.com</sub> | 713 | [178](https://news.ycombinator.com/item?id=50861500) |
| 2 | [I found re-used images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) <sub>science.caseyhandmer.com</sub> | 695 | [313](https://news.ycombinator.com/item?id=50870018) |
| 3 | [Ask HN: What are you optimistic about?](https://news.ycombinator.com/item?id=50872798) <sub>news.ycombinator.com</sub> | 558 | [1079](https://news.ycombinator.com/item?id=50872798) |
| 4 | [The abc conjecture \[pdf\]](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) <sub>github.com</sub> | 526 | [495](https://news.ycombinator.com/item?id=50867875) |
| 5 | [Apple's password reset is offline with error 503](https://iforgot.apple.com/) <sub>iforgot.apple.com</sub> | 349 | [197](https://news.ycombinator.com/item?id=50875702) |
| 6 | [Disappearing White Christmas](https://www.adriankrebs.ch/blog/white-christmas/) <sub>adriankrebs.ch</sub> | 343 | [184](https://news.ycombinator.com/item?id=50874752) |
| 7 | [Ask HN: What are your favorite niche books?](https://news.ycombinator.com/item?id=50865757) <sub>news.ycombinator.com</sub> | 325 | [394](https://news.ycombinator.com/item?id=50865757) |
| 8 | [Memory safe C and C++, checked at compile time](https://safe-c-project.github.io/) <sub>safe-c-project.github.io</sub> | 323 | [228](https://news.ycombinator.com/item?id=50873078) |
| 9 | [TableTop-Beamer: Atmospheric projection mapping for tabletop board games](https://github.com/McFredward/TableTop-Beamer) <sub>github.com</sub> | 317 | [62](https://news.ycombinator.com/item?id=50867196) |
| 10 | [MediaTek AP driver: WPA2/WPA3 auth bypass, SAE key recovery, pre-auth DoS, more](https://www.openwall.com/lists/oss-security/2026/12/12/5) <sub>openwall.com</sub> | 315 | [91](https://news.ycombinator.com/item?id=50867581) |
<!-- digest:end -->
