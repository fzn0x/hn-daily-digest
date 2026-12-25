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
### Latest: [2026-12-25](archive/2026/12/2026-12-25.md)

Top 10 of 30 stories so far, last updated 2026-12-25 01:21 UTC. **57** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Shellvetica](https://eieio.games/shellvetica/) <sub>eieio.games</sub> | 1340 | [164](https://news.ycombinator.com/item?id=51025885) |
| 2 | [Jensen Huang says Nvidia will now be a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) <sub>vectorwire.ai</sub> | 1075 | [653](https://news.ycombinator.com/item?id=51036170) |
| 3 | [Open-source AI backers are organizing for a Washington fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight) <sub>semafor.com</sub> | 958 | [350](https://news.ycombinator.com/item?id=51027595) |
| 4 | [Tell HN: Merry Christmas](https://news.ycombinator.com/item?id=51039205) <sub>news.ycombinator.com</sub> | 812 | [268](https://news.ycombinator.com/item?id=51039205) |
| 5 | [Dutch court orders Meta to halt sales of smart glasses in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) <sub>reuters.com</sub> | 662 | [1012](https://news.ycombinator.com/item?id=51036098) |
| 6 | [Getting Started with Open Models](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0) <sub>gist.github.com</sub> | 660 | [90](https://news.ycombinator.com/item?id=50991550) |
| 7 | [An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) <sub>jeffgeerling.com</sub> | 405 | [195](https://news.ycombinator.com/item?id=51039008) |
| 8 | [Backdoor in upstream anacron since Dec 2025](https://www.openwall.com/lists/oss-security/2026/12/24/12) <sub>openwall.com</sub> | 286 | [61](https://news.ycombinator.com/item?id=51041924) |
| 9 | [New technology can diagnose four deadly diseases in an hour with little blood](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) <sub>conductorshare.nd.edu</sub> | 221 | [99](https://news.ycombinator.com/item?id=51035653) |
| 10 | [Show HN: I rebuilt 5.3 km of the Berlin Wall in 3D, with its 1984 graffiti](https://mackgrenfell.com/berlin-wall) <sub>mackgrenfell.com</sub> | 204 | [83](https://news.ycombinator.com/item?id=51035998) |
<!-- digest:end -->
