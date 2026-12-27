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

Top 10 of 47 stories so far, last updated 2026-12-27 13:19 UTC. **59** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Tell HN: Everyone is building something and no one is using anything](https://news.ycombinator.com/item?id=51061881) <sub>news.ycombinator.com</sub> | 1527 | [1081](https://news.ycombinator.com/item?id=51061881) |
| 2 | [Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap) <sub>epoch.ai</sub> | 1090 | [426](https://news.ycombinator.com/item?id=51062875) |
| 3 | [The bitter lesson of biology: Compute doesn’t always win](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) <sub>aaronfeller.substack.com</sub> | 420 | [423](https://news.ycombinator.com/item?id=51061657) |
| 4 | [Filling arbitrary shapes with non-overlapping procedural floral patterns](https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/) <sub>media.mit.edu</sub> | 391 | [30](https://news.ycombinator.com/item?id=51065904) |
| 5 | [Pill designed to remove radioactive metals well tolerated in first human trial](https://www.michiganmedicine.org/health-lab/pill-designed-remove-radioactive-metals-well-tolerated-first-human-trial) <sub>michiganmedicine.org</sub> | 331 | [78](https://news.ycombinator.com/item?id=51055663) |
| 6 | [Roughly Here: Finds where you are from network delay alone](https://roughlyhere.com/) <sub>roughlyhere.com</sub> | 329 | [139](https://news.ycombinator.com/item?id=51053815) |
| 7 | [Pebble mosaic found at the school where Aristotle taught Alexander the Great](https://archaeologymag.com/2026/12/pebble-mosaic-found-at-the-school-mieza-greece/) <sub>archaeologymag.com</sub> | 242 | [72](https://news.ycombinator.com/item?id=51057952) |
| 8 | [Proxmox VE flaw lets container console users run commands as root on the host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) <sub>stepsecurity.io</sub> | 208 | [87](https://news.ycombinator.com/item?id=51063954) |
| 9 | [UK Pirate Radio – Archive of British pirate radio stations](https://ukpirateradio.co.uk/) <sub>ukpirateradio.co.uk</sub> | 206 | [64](https://news.ycombinator.com/item?id=51066416) |
| 10 | [Japan's word of the year is 'gyurareru', a term for losing your job to AI](https://www.nippon.com/en/articles/-/58275) <sub>nippon.com</sub> | 191 | [119](https://news.ycombinator.com/item?id=51072023) |
<!-- digest:end -->
