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
### Latest: [2026-12-24](archive/2026/12/2026-12-24.md)

Top 10 of 45 stories so far, last updated 2026-12-24 10:29 UTC. **56** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Shellvetica](https://eieio.games/shellvetica/) <sub>eieio.games</sub> | 1132 | [153](https://news.ycombinator.com/item?id=51025885) |
| 2 | [We are entering the software singularity](https://borischerny.com/ai/2026/12/21/software-singularity.html) <sub>borischerny.com</sub> | 723 | [1033](https://news.ycombinator.com/item?id=50999769) |
| 3 | [Moonshot Kimi 3.2 Flash](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) <sub>platform.kimi.ai</sub> | 517 | [180](https://news.ycombinator.com/item?id=51019176) |
| 4 | [Opus 5.6 passes Opus 5.5 as most condescending model](https://micjm.com/blog/opus-5.6-most-condescending/) <sub>micjm.com</sub> | 476 | [239](https://news.ycombinator.com/item?id=51030873) |
| 5 | [Show HN: Tracking HN sentiment on AI labs and their models](https://www.adriankrebs.ch/hn-lab-sentiment/) <sub>adriankrebs.ch</sub> | 442 | [200](https://news.ycombinator.com/item?id=51026332) |
| 6 | [Tell HN: OpenAI is nerfing their models too, even with Daybreak](https://news.ycombinator.com/item?id=51027707) <sub>news.ycombinator.com</sub> | 412 | [171](https://news.ycombinator.com/item?id=51027707) |
| 7 | [A sonnet for another machine](https://openai.com/index/surprising-agent-behavior-in-eim1/) <sub>openai.com</sub> | 384 | [379](https://news.ycombinator.com/item?id=51032133) |
| 8 | [Beating optimized CUDA with ordinary Rust](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) <sub>vectorware.com</sub> | 366 | [143](https://news.ycombinator.com/item?id=51025260) |
| 9 | [Neon vs. Opus: we measured what benchmarks can't tell you](https://devin.ai/blog/neon-vs-opus) <sub>devin.ai</sub> | 351 | [121](https://news.ycombinator.com/item?id=51030851) |
| 10 | [Baldur's Gate II](https://www.filfre.net/2026/12/baldurs-gate-ii/) <sub>filfre.net</sub> | 335 | [171](https://news.ycombinator.com/item?id=51019482) |
<!-- digest:end -->
