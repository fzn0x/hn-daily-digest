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
### Latest: [2026-12-28](archive/2026/12/2026-12-28.md)

Top 10 of 30 stories so far, last updated 2026-12-28 01:08 UTC. **60** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Pulling Up the Ladder, Locking Down the Future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) <sub>joshstrange.com</sub> | 982 | [455](https://news.ycombinator.com/item?id=51074546) |
| 2 | [Filling arbitrary shapes with non-overlapping procedural floral patterns](https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/) <sub>media.mit.edu</sub> | 592 | [46](https://news.ycombinator.com/item?id=51065904) |
| 3 | [New Collision Attacks on SHA-512](https://eprint.iacr.org/2026/3595) <sub>eprint.iacr.org</sub> | 544 | [169](https://news.ycombinator.com/item?id=51072633) |
| 4 | [Japan's word of the year is 'gyurareru', a term for losing your job to AI](https://www.nippon.com/en/articles/-/58275) <sub>nippon.com</sub> | 510 | [249](https://news.ycombinator.com/item?id=51072023) |
| 5 | [Asahi Linux Progress Linux 7.4](https://asahilinux.org/2026/12/progress-report-7-4/) <sub>asahilinux.org</sub> | 449 | [179](https://news.ycombinator.com/item?id=51072336) |
| 6 | [JSON Huang: an algorithm for parsing JSON on GPUs](http://chunkofcoal.com/posts/gpu-json/) <sub>chunkofcoal.com</sub> | 448 | [86](https://news.ycombinator.com/item?id=51075712) |
| 7 | [Ask HN: What is your favorite deep, elegant, or beautiful explanation?](https://news.ycombinator.com/item?id=51073273) <sub>news.ycombinator.com</sub> | 363 | [375](https://news.ycombinator.com/item?id=51073273) |
| 8 | [Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023](https://epoch.ai/data-insights/nvidia-euv-capacity-share) <sub>epoch.ai</sub> | 346 | [276](https://news.ycombinator.com/item?id=51073598) |
| 9 | [I spent 4 days trying to fake a human mouse](https://sylvestre.dev/blog/human-mouse-movement) <sub>sylvestre.dev</sub> | 344 | [97](https://news.ycombinator.com/item?id=51035710) |
| 10 | [Tinyapps.org: catalog of <1.44MB software for Windows and Mac](https://tinyapps.org/) <sub>tinyapps.org</sub> | 322 | [65](https://news.ycombinator.com/item?id=51073734) |
<!-- digest:end -->
