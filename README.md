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
### Latest: [2026-12-31](archive/2026/12/2026-12-31.md)

Top 10 of 30 stories so far, last updated 2026-12-31 06:25 UTC. **63** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Ask HN: Is requiring Full Disk Access for a coding test normal now?](https://news.ycombinator.com/item?id=51090202) <sub>news.ycombinator.com</sub> | 1114 | [753](https://news.ycombinator.com/item?id=51090202) |
| 2 | [Ladybird is now available for Windows](https://ladybird.org/posts/windows-alpha/) <sub>ladybird.org</sub> | 1055 | [489](https://news.ycombinator.com/item?id=51120999) |
| 3 | [How LLMs work, an intuitive and visual guide](https://www.jonathanlhuang.com/llms/) <sub>jonathanlhuang.com</sub> | 909 | [194](https://news.ycombinator.com/item?id=51120884) |
| 4 | [Shrooms.md – recreational drugs for your agent](https://github.com/xraymemory/shrooms.md) <sub>github.com</sub> | 482 | [147](https://news.ycombinator.com/item?id=51120843) |
| 5 | [NIST – Cryptographic Algorithm Transitions](https://csrc.nist.gov/projects/crypto-transitions) <sub>csrc.nist.gov</sub> | 476 | [315](https://news.ycombinator.com/item?id=51125724) |
| 6 | [Down the USB-C rabbit hole](https://chuck.is/usb-c/) <sub>chuck.is</sub> | 383 | [230](https://news.ycombinator.com/item?id=51121362) |
| 7 | [Anthropic replaced the spyware Umber Finch with another: Glistening Summit](https://www.reddit.com/r/Anthropic/comments/1yxbzbi/they_just_replaced_the_spyware_with_another/) <sub>reddit.com</sub> | 382 | [96](https://news.ycombinator.com/item?id=51127182) |
| 8 | [RSS is the modern web at a more sensible pace](https://chrs.wales/posts/rss-is-the-best-social-media-networkplatformprotocol,-heres-why.html) <sub>chrs.wales</sub> | 374 | [149](https://news.ycombinator.com/item?id=51123718) |
| 9 | [Vegetables are now half as nutritious than 60 years ago](https://www.independent.co.uk/news/uk/home-news/vegetables-nutrition-carrots-soil-quality-decline-b3110058.html) <sub>independent.co.uk</sub> | 310 | [142](https://news.ycombinator.com/item?id=51120890) |
| 10 | [Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color \[video\]](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) <sub>media.ccc.de</sub> | 191 | [53](https://news.ycombinator.com/item?id=51118740) |
<!-- digest:end -->
