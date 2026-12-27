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
### Latest: [2026-12-27](archive/2026/12/2026-12-27.md)

Top 10 of 30 stories so far, last updated 2026-12-27 05:45 UTC. **59** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Tell HN: Everyone is building something and no one is using anything](https://news.ycombinator.com/item?id=51061881) <sub>news.ycombinator.com</sub> | 1527 | [1081](https://news.ycombinator.com/item?id=51061881) |
| 2 | [Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap) <sub>epoch.ai</sub> | 913 | [371](https://news.ycombinator.com/item?id=51062875) |
| 3 | [The bitter lesson of biology: Compute doesn’t always win](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) <sub>aaronfeller.substack.com</sub> | 333 | [355](https://news.ycombinator.com/item?id=51061657) |
| 4 | [Pill designed to remove radioactive metals well tolerated in first human trial](https://www.michiganmedicine.org/health-lab/pill-designed-remove-radioactive-metals-well-tolerated-first-human-trial) <sub>michiganmedicine.org</sub> | 290 | [72](https://news.ycombinator.com/item?id=51055663) |
| 5 | [Roughly Here: Finds where you are from network delay alone](https://roughlyhere.com/) <sub>roughlyhere.com</sub> | 262 | [110](https://news.ycombinator.com/item?id=51053815) |
| 6 | [Pebble mosaic found at the school where Aristotle taught Alexander the Great](https://archaeologymag.com/2026/12/pebble-mosaic-found-at-the-school-mieza-greece/) <sub>archaeologymag.com</sub> | 204 | [51](https://news.ycombinator.com/item?id=51057952) |
| 7 | [Proxmox VE flaw lets container console users run commands as root on the host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) <sub>stepsecurity.io</sub> | 169 | [79](https://news.ycombinator.com/item?id=51063954) |
| 8 | [Project Skymetal: Incrementally Porting Bazel from Java to Rust](https://github.com/bazelbuild/bazel/issues/32824) <sub>github.com</sub> | 167 | [31](https://news.ycombinator.com/item?id=51052680) |
| 9 | [UK Pirate Radio – Archive of British pirate radio stations](https://ukpirateradio.co.uk/) <sub>ukpirateradio.co.uk</sub> | 163 | [43](https://news.ycombinator.com/item?id=51066416) |
| 10 | [We Built the Saturn V](https://www.smithsonianmag.com/air-space-magazine/we-built-saturn-v-180964759/) <sub>smithsonianmag.com</sub> | 151 | [49](https://news.ycombinator.com/item?id=51032454) |
<!-- digest:end -->
