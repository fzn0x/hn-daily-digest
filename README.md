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
### Latest: [2026-12-02](archive/2026/12/2026-12-02.md)

Top 10 of 30 stories so far, last updated 2026-12-02 15:15 UTC. **34** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo) <sub>aboutamazon.com</sub> | 1653 | [646](https://news.ycombinator.com/item?id=50718402) |
| 2 | [Cryptopocalypse](https://www.argmin.net/p/cryptopocalypse) <sub>argmin.net</sub> | 698 | [380](https://news.ycombinator.com/item?id=50716305) |
| 3 | [Ty 1.0: Fast Python type checker and language server](https://astral.sh/blog/ty-1.0) <sub>astral.sh</sub> | 654 | [148](https://news.ycombinator.com/item?id=50717444) |
| 4 | [Advent of Code 2026](https://adventofcode.com/) <sub>adventofcode.com</sub> | 624 | [627](https://news.ycombinator.com/item?id=50698717) |
| 5 | [Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) <sub>requesty.ai</sub> | 432 | [194](https://news.ycombinator.com/item?id=50717029) |
| 6 | [Micromorts – visualizing your chances of dying doing everyday activities](https://hugo0.com/micromorts) <sub>hugo0.com</sub> | 397 | [204](https://news.ycombinator.com/item?id=50715275) |
| 7 | [CellGemma – Model built to help accelerate discovery of new cancer therapies](https://deepmind.google/models/gemma/cellgemma/) <sub>deepmind.google</sub> | 381 | [85](https://news.ycombinator.com/item?id=50726701) |
| 8 | [ATProto's private data protocol is now in beta](https://atproto.com/blog/the-spaces-public-beta-is-now-live) <sub>atproto.com</sub> | 372 | [154](https://news.ycombinator.com/item?id=50719485) |
| 9 | [Code-driven AI illustrations are more useful than images from image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) <sub>simonwillison.net</sub> | 347 | [167](https://news.ycombinator.com/item?id=50724017) |
| 10 | [Don't Trust People Who Talk Like This](https://www.honest-broker.com/p/dont-trust-people-who-talk-like-this) <sub>honest-broker.com</sub> | 335 | [158](https://news.ycombinator.com/item?id=50728302) |
<!-- digest:end -->
