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
### Latest: [2026-12-01](archive/2026/12/2026-12-01.md)

Top 10 of 30 stories so far, last updated 2026-12-01 16:10 UTC. **33** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/) <sub>cirg.org</sub> | 748 | [396](https://news.ycombinator.com/item?id=50707834) |
| 2 | [Best Buy Putting 4K UHD Discs Back on Store Shelves](https://www.mediaplaynews.com/the-odyssey-was-not-a-one-off-best-buy-putting-4k-uhd-discs-back-on-store-shelves/) <sub>mediaplaynews.com</sub> | 588 | [436](https://news.ycombinator.com/item?id=50707866) |
| 3 | [CrowdGPT – A Collaboratively Trained AI](https://www.crowdgpt.net/) <sub>crowdgpt.net</sub> | 549 | [208](https://news.ycombinator.com/item?id=50705136) |
| 4 | [Hetzner Inference API](https://www.hetzner.com/ai/inference-api/) <sub>hetzner.com</sub> | 410 | [139](https://news.ycombinator.com/item?id=50712416) |
| 5 | [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) <sub>newsletter.maartengrootendorst.com</sub> | 407 | [66](https://news.ycombinator.com/item?id=50702171) |
| 6 | [Advent of Code 2026](https://adventofcode.com/2026) <sub>adventofcode.com</sub> | 381 | [173](https://news.ycombinator.com/item?id=50714945) |
| 7 | [Bob's Company](https://lucumr.pocoo.org/2026/11/28/bob/) <sub>lucumr.pocoo.org</sub> | 366 | [207](https://news.ycombinator.com/item?id=50712373) |
| 8 | [Writing a paper is no longer a signal](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) <sub>lemire.me</sub> | 345 | [270](https://news.ycombinator.com/item?id=50706635) |
| 9 | [Usb2shell: Root on Linux from a USB Plug-In](https://usb2shell.com/) <sub>usb2shell.com</sub> | 334 | [147](https://news.ycombinator.com/item?id=50706614) |
| 10 | [Advent of Puzzles – An advent calendar with 25 logic puzzles](https://adventofpuzzles.io/) <sub>adventofpuzzles.io</sub> | 325 | [75](https://news.ycombinator.com/item?id=50708657) |
<!-- digest:end -->
