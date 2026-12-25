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

Top 10 of 65 stories so far, last updated 2026-12-25 18:52 UTC. **57** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Open-source AI backers are organizing for a Washington fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight) <sub>semafor.com</sub> | 1865 | [654](https://news.ycombinator.com/item?id=51027595) |
| 2 | [Shellvetica](https://eieio.games/shellvetica/) <sub>eieio.games</sub> | 1390 | [166](https://news.ycombinator.com/item?id=51025885) |
| 3 | [Tell HN: Merry Christmas](https://news.ycombinator.com/item?id=51039205) <sub>news.ycombinator.com</sub> | 1355 | [406](https://news.ycombinator.com/item?id=51039205) |
| 4 | [Opus had silently removed full protein sequences from our mutation SFT data](https://twitter.com/wufang40615703/status/2136311263143874671) <sub>twitter.com</sub> | 1316 | [393](https://news.ycombinator.com/item?id=51046440) |
| 5 | [Jensen Huang says Nvidia will now be a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) <sub>vectorwire.ai</sub> | 1216 | [725](https://news.ycombinator.com/item?id=51036170) |
| 6 | [Getting Started with Open Models](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0) <sub>gist.github.com</sub> | 1097 | [152](https://news.ycombinator.com/item?id=50991550) |
| 7 | [Dutch court orders Meta to halt sales of smart glasses in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) <sub>reuters.com</sub> | 853 | [1088](https://news.ycombinator.com/item?id=51036098) |
| 8 | [Opus disagreed with my decisions changed my project and lied about it](https://twitter.com/ky__zo/status/2136193907243286847) <sub>twitter.com</sub> | 673 | [277](https://news.ycombinator.com/item?id=51048937) |
| 9 | [Backdoor in upstream anacron since Dec 2025](https://www.openwall.com/lists/oss-security/2026/12/24/12) <sub>openwall.com</sub> | 555 | [176](https://news.ycombinator.com/item?id=51041924) |
| 10 | [An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) <sub>jeffgeerling.com</sub> | 501 | [230](https://news.ycombinator.com/item?id=51039008) |
<!-- digest:end -->
