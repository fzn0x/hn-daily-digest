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
### Latest: [2026-12-09](archive/2026/12/2026-12-09.md)

Top 10 of 30 stories so far, last updated 2026-12-09 05:49 UTC. **41** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) <sub>blog.google</sub> | 950 | [473](https://news.ycombinator.com/item?id=50810966) |
| 2 | [On Donald Knuth’s lecture “Claude and The Art of Computer Programming”](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) <sub>lesswrong.com</sub> | 778 | [534](https://news.ycombinator.com/item?id=50809071) |
| 3 | [Security Update Regarding HashiCorp CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) <sub>discuss.hashicorp.com</sub> | 771 | [331](https://news.ycombinator.com/item?id=50807594) |
| 4 | [Ask HN: I'm burned out](https://news.ycombinator.com/item?id=50808749) <sub>news.ycombinator.com</sub> | 767 | [420](https://news.ycombinator.com/item?id=50808749) |
| 5 | [The EU is sneaking Chat Control through the backdoor](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) <sub>thomasfazi.com</sub> | 743 | [290](https://news.ycombinator.com/item?id=50810882) |
| 6 | [State of AI, 2026](https://openrouter.ai/state-of-ai/2026) <sub>openrouter.ai</sub> | 392 | [134](https://news.ycombinator.com/item?id=50810899) |
| 7 | [Vega](https://www.nianticspatial.com/blog/vega) <sub>nianticspatial.com</sub> | 354 | [87](https://news.ycombinator.com/item?id=50813095) |
| 8 | [After the Lead Detonation in Iowa](https://www.science.org/content/blog-post/after-lead-detonation-iowa) <sub>science.org</sub> | 323 | [209](https://news.ycombinator.com/item?id=50814491) |
| 9 | [Local LLM development is here?](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/) <sub>blog.klabbet.com</sub> | 310 | [309](https://news.ycombinator.com/item?id=50806994) |
| 10 | [Frank Miller has died](https://www.hollywoodreporter.com/movies/movie-news/frank-miller-dead-batman-dark-knight-returns-sin-city-1236771716/) <sub>hollywoodreporter.com</sub> | 286 | [131](https://news.ycombinator.com/item?id=50811152) |
<!-- digest:end -->
