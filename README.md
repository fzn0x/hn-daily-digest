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
### Latest: [2026-12-22](archive/2026/12/2026-12-22.md)

Top 10 of 73 stories so far, last updated 2026-12-22 19:26 UTC. **54** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [“I can't give you that tokenizer”](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) <sub>claude.ai</sub> | 2763 | [748](https://news.ycombinator.com/item?id=50999227) |
| 2 | [Claude won't finish an XSS audit on my own website without “Defense Access”](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) <sub>comentr.com</sub> | 1549 | [469](https://news.ycombinator.com/item?id=51002442) |
| 3 | [Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) <sub>anthropic.com</sub> | 1183 | [1280](https://news.ycombinator.com/item?id=50995718) |
| 4 | [Ask HN: Any way we could have an additional, non-AI frontpage?](https://news.ycombinator.com/item?id=51004044) <sub>news.ycombinator.com</sub> | 1180 | [509](https://news.ycombinator.com/item?id=51004044) |
| 5 | [DeepSeek prices may be causing Anthropic to influence government regulations](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) <sub>mutable.cc</sub> | 1150 | [585](https://news.ycombinator.com/item?id=51000839) |
| 6 | [Ask HN: Where did you move to from Claude Code](https://news.ycombinator.com/item?id=51002896) <sub>news.ycombinator.com</sub> | 1046 | [446](https://news.ycombinator.com/item?id=51002896) |
| 7 | [Pi Roam](https://pi.dev/roam) <sub>pi.dev</sub> | 832 | [230](https://news.ycombinator.com/item?id=50993391) |
| 8 | [Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/) <sub>mistral.ai</sub> | 766 | [153](https://news.ycombinator.com/item?id=51008586) |
| 9 | [Upload your agent logs to accelerate open-source LLM research](https://commontraces.org/) <sub>commontraces.org</sub> | 750 | [249](https://news.ycombinator.com/item?id=50996047) |
| 10 | [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash) <sub>kimi.ai</sub> | 609 | [117](https://news.ycombinator.com/item?id=51000756) |
<!-- digest:end -->
