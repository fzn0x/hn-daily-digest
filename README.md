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

Top 10 of 42 stories so far, last updated 2026-12-17 06:51 UTC. **49** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [The end of Anna's Archive](https://annas-archive.gl/) <sub>annas-archive.gl</sub> | 2833 | [691](https://news.ycombinator.com/item?id=50924202) |
| 2 | [Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving](https://news.ycombinator.com/item?id=50927980) <sub>news.ycombinator.com</sub> | 1135 | [446](https://news.ycombinator.com/item?id=50927980) |
| 3 | [Own Your Phone](https://www.ownyourphone.org/) <sub>ownyourphone.org</sub> | 981 | [274](https://news.ycombinator.com/item?id=50925154) |
| 4 | [Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) <sub>blog.google</sub> | 676 | [312](https://news.ycombinator.com/item?id=50921547) |
| 5 | [Opensky – Open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) <sub>github.com</sub> | 484 | [121](https://news.ycombinator.com/item?id=50920909) |
| 6 | [Allstate has been attacked almost continuously by AI tools](https://www.allstate.com/serviceupdate) <sub>allstate.com</sub> | 479 | [357](https://news.ycombinator.com/item?id=50921788) |
| 7 | [Micron and Apple expand partnership with American-made memory](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) <sub>apple.com</sub> | 461 | [216](https://news.ycombinator.com/item?id=50920167) |
| 8 | [AI undermines decades of research on effective problem solving](https://www.fast.ai/posts/2026-12-09-problem-finding/) <sub>fast.ai</sub> | 453 | [196](https://news.ycombinator.com/item?id=50921804) |
| 9 | [Volumetric clouds in WebGL 2, rendered in real time in the browser](https://cloud-lab-lovis.vercel.app) <sub>cloud-lab-lovis.vercel.app</sub> | 435 | [86](https://news.ycombinator.com/item?id=50917360) |
| 10 | [Tapping Don't Allow did not stop an app from accessing camera in iOS](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) <sub>dbg.re</sub> | 409 | [119](https://news.ycombinator.com/item?id=50924548) |
<!-- digest:end -->
