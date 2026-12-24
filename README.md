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

Top 10 of 72 stories so far, last updated 2026-12-24 18:53 UTC. **56** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Shellvetica](https://eieio.games/shellvetica/) <sub>eieio.games</sub> | 1275 | [163](https://news.ycombinator.com/item?id=51025885) |
| 2 | [Jensen Huang says Nvidia will now be a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) <sub>vectorwire.ai</sub> | 877 | [521](https://news.ycombinator.com/item?id=51036170) |
| 3 | [We are entering the software singularity](https://borischerny.com/ai/2026/12/21/software-singularity.html) <sub>borischerny.com</sub> | 723 | [1033](https://news.ycombinator.com/item?id=50999769) |
| 4 | [Neutrino-2: Frontier 26B Reasoning in 4.8 GB](https://www.fermionresearch.com/research/neutrino-2/) <sub>fermionresearch.com</sub> | 644 | [299](https://news.ycombinator.com/item?id=51033885) |
| 5 | [Moonshot Kimi 3.2 Flash](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) <sub>platform.kimi.ai</sub> | 517 | [180](https://news.ycombinator.com/item?id=51019176) |
| 6 | [Opus 5.6 passes Opus 5.5 as most condescending model](https://micjm.com/blog/opus-5.6-most-condescending/) <sub>micjm.com</sub> | 476 | [239](https://news.ycombinator.com/item?id=51030873) |
| 7 | [Show HN: Tracking HN sentiment on AI labs and their models](https://www.adriankrebs.ch/hn-lab-sentiment/) <sub>adriankrebs.ch</sub> | 442 | [200](https://news.ycombinator.com/item?id=51026332) |
| 8 | [Tell HN: OpenAI is nerfing their models too, even with Daybreak](https://news.ycombinator.com/item?id=51027707) <sub>news.ycombinator.com</sub> | 412 | [171](https://news.ycombinator.com/item?id=51027707) |
| 9 | [Tell HN: Merry Christmas](https://news.ycombinator.com/item?id=51039205) <sub>news.ycombinator.com</sub> | 409 | [120](https://news.ycombinator.com/item?id=51039205) |
| 10 | [Dutch court orders Meta to halt sales of smart glasses in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) <sub>reuters.com</sub> | 402 | [868](https://news.ycombinator.com/item?id=51036098) |
<!-- digest:end -->
