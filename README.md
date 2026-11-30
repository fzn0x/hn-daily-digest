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
### Latest: [2026-11-30](archive/2026/11/2026-11-30.md)

Top 10 of 73 stories so far, last updated 2026-11-30 22:36 UTC. **32** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Why I can't sell you a €1 email inbox](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) <sub>jannis.io</sub> | 810 | [347](https://news.ycombinator.com/item?id=50690685) |
| 2 | [Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver) <sub>github.com</sub> | 737 | [381](https://news.ycombinator.com/item?id=50698903) |
| 3 | [Google Antigravity ACP using "custom-agent" consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) <sub>github.com</sub> | 585 | [291](https://news.ycombinator.com/item?id=50686688) |
| 4 | [Banned from Google?](https://bannedfromgoogle.com/) <sub>bannedfromgoogle.com</sub> | 517 | [261](https://news.ycombinator.com/item?id=50693315) |
| 5 | [I built an LLM where Gemini 4 wrote the initial weights as code](https://weights-as-code.pages.dev/) <sub>weights-as-code.pages.dev</sub> | 454 | [146](https://news.ycombinator.com/item?id=50699217) |
| 6 | [Sudoku's Hidden Rule](https://cyrusjavan.com/posts/solving-with-uniqueness/) <sub>cyrusjavan.com</sub> | 450 | [205](https://news.ycombinator.com/item?id=50695539) |
| 7 | [Cryptanalytic result from Anthropic: paper title leaked](https://twitter.com/justalexoki/status/2127397764250456277) <sub>twitter.com</sub> | 430 | [567](https://news.ycombinator.com/item?id=50701252) |
| 8 | [Roc version 0.1.0, eight years in the making](https://rtfeldman.com/roc-0.1.0) <sub>rtfeldman.com</sub> | 415 | [107](https://news.ycombinator.com/item?id=50698834) |
| 9 | [Anthropic has made a major breakthrough in theoretical cryptanalysis](https://twitter.com/AndrewCurran_/status/2127127873802911864) <sub>twitter.com</sub> | 412 | [362](https://news.ycombinator.com/item?id=50691466) |
| 10 | [If you want failover to work well, use it often](https://bencane.com/posts/2026-11-25-failover-often/) <sub>bencane.com</sub> | 396 | [89](https://news.ycombinator.com/item?id=50689816) |
<!-- digest:end -->
