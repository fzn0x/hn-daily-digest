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
### Latest: [2026-12-05](archive/2026/12/2026-12-05.md)

Top 10 of 45 stories so far, last updated 2026-12-05 11:57 UTC. **37** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) <sub>an.dywa.ng</sub> | 917 | [627](https://news.ycombinator.com/item?id=50762585) |
| 2 | [My OpenAI Dot made a discovery without me asking](https://echo.ls/dots-cwc/) <sub>echo.ls</sub> | 641 | [309](https://news.ycombinator.com/item?id=50768834) |
| 3 | [Intellectual Debt After Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) <sub>noemamag.com</sub> | 596 | [405](https://news.ycombinator.com/item?id=50757517) |
| 4 | [CleanYourTV: Remove Ads and Bloat from Android TV and Google TV](https://cleanyour.tv) <sub>cleanyour.tv</sub> | 538 | [181](https://news.ycombinator.com/item?id=50762368) |
| 5 | [Into which trinitarian heresy hath ye fallen?](https://blesswrong.com) <sub>blesswrong.com</sub> | 504 | [360](https://news.ycombinator.com/item?id=50764235) |
| 6 | [I just heard from a reliable source that ECC P-256 was broken](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) <sub>schneier.com</sub> | 458 | [195](https://news.ycombinator.com/item?id=50767100) |
| 7 | [Claude still falls for old jailbreak exploits](https://spectrum.ieee.org/anthropic-ipo-security) <sub>spectrum.ieee.org</sub> | 371 | [219](https://news.ycombinator.com/item?id=50764475) |
| 8 | [How I almost found the eMudhra d=4 Private Key](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) <sub>blog.hboeck.de</sub> | 352 | [74](https://news.ycombinator.com/item?id=50758376) |
| 9 | [An OS with no threads: The Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/) <sub>timdbg.com</sub> | 338 | [150](https://news.ycombinator.com/item?id=50758542) |
| 10 | [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) <sub>github.com</sub> | 315 | [137](https://news.ycombinator.com/item?id=50762625) |
<!-- digest:end -->
