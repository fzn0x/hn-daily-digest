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
### Latest: [2026-12-04](archive/2026/12/2026-12-04.md)

Top 10 of 56 stories so far, last updated 2026-12-04 20:52 UTC. **36** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Prelude 9B open European model](https://openeurollm.eu/blog/prelude-announcement) <sub>openeurollm.eu</sub> | 891 | [229](https://news.ycombinator.com/item?id=50749376) |
| 2 | [Rex is now available to everyone](https://www.superlogical.com/updates/rex-available-to-everyone) <sub>superlogical.com</sub> | 866 | [295](https://news.ycombinator.com/item?id=50749139) |
| 3 | [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) <sub>blog.cloudflare.com</sub> | 848 | [425](https://news.ycombinator.com/item?id=50744609) |
| 4 | [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) <sub>huggingface.co</sub> | 680 | [148](https://news.ycombinator.com/item?id=50755448) |
| 5 | [How far behind are open-weight models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) <sub>sebastianraschka.com</sub> | 668 | [529](https://news.ycombinator.com/item?id=50748168) |
| 6 | [I quit big tech to build with AI](https://drawsolve.com/blog/building-with-ai) <sub>drawsolve.com</sub> | 576 | [278](https://news.ycombinator.com/item?id=50754860) |
| 7 | [US banks are sharing Social Security numbers with advertising giants Reddit, X](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/) <sub>melurna.com</sub> | 561 | [216](https://news.ycombinator.com/item?id=50759957) |
| 8 | [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) <sub>an.dywa.ng</sub> | 544 | [355](https://news.ycombinator.com/item?id=50762585) |
| 9 | [Google sent me to collections: GCP's 20-min AI alert fired 10h late ($76K bill)](https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/) <sub>reddit.com</sub> | 498 | [298](https://news.ycombinator.com/item?id=50760520) |
| 10 | [MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4) <sub>github.com</sub> | 495 | [169](https://news.ycombinator.com/item?id=50747624) |
<!-- digest:end -->
