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
### Latest: [2026-12-12](archive/2026/12/2026-12-12.md)

Top 10 of 30 stories so far, last updated 2026-12-12 15:33 UTC. **44** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) <sub>openai.com</sub> | 1595 | [877](https://news.ycombinator.com/item?id=50857431) |
| 2 | [Portable Markdown – A PDF Alternative](https://portablemarkdown.com) <sub>portablemarkdown.com</sub> | 498 | [224](https://news.ycombinator.com/item?id=50859578) |
| 3 | [A Statement from Cryptography Researchers](https://cryptography-letter.ai) <sub>cryptography-letter.ai</sub> | 487 | [149](https://news.ycombinator.com/item?id=50852427) |
| 4 | [How Diplomats See the World](https://asteriskmag.com/issues/15/how-diplomats-see-the-world) <sub>asteriskmag.com</sub> | 422 | [96](https://news.ycombinator.com/item?id=50861500) |
| 5 | [Jank is being renamed to ClojureNative](https://jank-lang.org/blog/2026-12-11-clojurenative/) <sub>jank-lang.org</sub> | 417 | [77](https://news.ycombinator.com/item?id=50857365) |
| 6 | [Search smuggling: AI rigs its research to prove its point](https://www.danshapiro.com/blog/2026/12/search-smuggling/) <sub>danshapiro.com</sub> | 411 | [123](https://news.ycombinator.com/item?id=50863065) |
| 7 | [Detecting unreported random number generation in scientific papers](https://moreisdifferent.blog/p/detecting-random-number-generator) <sub>moreisdifferent.blog</sub> | 404 | [111](https://news.ycombinator.com/item?id=50859662) |
| 8 | [Cosmopolitan v5.0](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) <sub>github.com</sub> | 353 | [89](https://news.ycombinator.com/item?id=50860580) |
| 9 | [Show HN: I built a retro game console for my kids](https://simedw.com/2026/12/10/skiva-retro-console/) <sub>simedw.com</sub> | 326 | [81](https://news.ycombinator.com/item?id=50838363) |
| 10 | [Ask HN: Technical books for learning AI?](https://news.ycombinator.com/item?id=50854831) <sub>news.ycombinator.com</sub> | 283 | [122](https://news.ycombinator.com/item?id=50854831) |
<!-- digest:end -->
