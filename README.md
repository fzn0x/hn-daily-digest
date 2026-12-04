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

Top 10 of 30 stories so far, last updated 2026-12-04 09:42 UTC. **36** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Prelude 9B open European model](https://openeurollm.eu/blog/prelude-announcement) <sub>openeurollm.eu</sub> | 891 | [229](https://news.ycombinator.com/item?id=50749376) |
| 2 | [Rex is now available to everyone](https://www.superlogical.com/updates/rex-available-to-everyone) <sub>superlogical.com</sub> | 866 | [295](https://news.ycombinator.com/item?id=50749139) |
| 3 | [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) <sub>blog.cloudflare.com</sub> | 848 | [425](https://news.ycombinator.com/item?id=50744609) |
| 4 | [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) <sub>huggingface.co</sub> | 680 | [148](https://news.ycombinator.com/item?id=50755448) |
| 5 | [How far behind are open-weight models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) <sub>sebastianraschka.com</sub> | 668 | [529](https://news.ycombinator.com/item?id=50748168) |
| 6 | [I quit big tech to build with AI](https://drawsolve.com/blog/building-with-ai) <sub>drawsolve.com</sub> | 576 | [278](https://news.ycombinator.com/item?id=50754860) |
| 7 | [MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4) <sub>github.com</sub> | 495 | [169](https://news.ycombinator.com/item?id=50747624) |
| 8 | [Laravel for COBOL](https://github.com/pihedy/laravel-cobol) <sub>github.com</sub> | 435 | [137](https://news.ycombinator.com/item?id=50748433) |
| 9 | [Post-quantum key exchange in Tailscale v1.106](https://tailscale.com/blog/pqc-key-exchange) <sub>tailscale.com</sub> | 426 | [72](https://news.ycombinator.com/item?id=50750276) |
| 10 | [Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) <sub>axel-labs.com</sub> | 329 | [69](https://news.ycombinator.com/item?id=50751970) |
<!-- digest:end -->
