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
### Latest: [2026-12-17](archive/2026/12/2026-12-17.md)

Top 10 of 30 stories so far, last updated 2026-12-17 00:06 UTC. **49** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [The end of Anna's Archive](https://annas-archive.gl/) <sub>annas-archive.gl</sub> | 2058 | [469](https://news.ycombinator.com/item?id=50924202) |
| 2 | [Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) <sub>blog.google</sub> | 622 | [296](https://news.ycombinator.com/item?id=50921547) |
| 3 | [Own Your Phone Initiative](https://www.ownyourphone.org/) <sub>ownyourphone.org</sub> | 568 | [186](https://news.ycombinator.com/item?id=50925154) |
| 4 | [Volumetric clouds in WebGL 2, rendered in real time in the browser](https://cloud-lab-lovis.vercel.app) <sub>cloud-lab-lovis.vercel.app</sub> | 435 | [86](https://news.ycombinator.com/item?id=50917360) |
| 5 | [Opensky – Open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) <sub>github.com</sub> | 413 | [106](https://news.ycombinator.com/item?id=50920909) |
| 6 | [Micron and Apple expand partnership with American-made memory](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) <sub>apple.com</sub> | 405 | [187](https://news.ycombinator.com/item?id=50920167) |
| 7 | [Allstate has been attacked almost continuously by AI tools](https://www.allstate.com/serviceupdate) <sub>allstate.com</sub> | 396 | [306](https://news.ycombinator.com/item?id=50921788) |
| 8 | [AI undermines decades of research on effective problem solving](https://www.fast.ai/posts/2026-12-09-problem-finding/) <sub>fast.ai</sub> | 339 | [155](https://news.ycombinator.com/item?id=50921804) |
| 9 | [Tapping Don't Allow did not stop an app from accessing camera in iOS](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) <sub>dbg.re</sub> | 292 | [81](https://news.ycombinator.com/item?id=50924548) |
| 10 | [Ubiquiti Introduces UniFi Remote and Hardware KVM](https://blog.ui.com/article/introducing-unifi-remote) <sub>blog.ui.com</sub> | 273 | [119](https://news.ycombinator.com/item?id=50918356) |
<!-- digest:end -->
