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

Top 10 of 73 stories so far, last updated 2026-12-17 19:49 UTC. **49** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [The end of Anna's Archive](https://annas-archive.gl/) <sub>annas-archive.gl</sub> | 3442 | [846](https://news.ycombinator.com/item?id=50924202) |
| 2 | [Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving](https://news.ycombinator.com/item?id=50927980) <sub>news.ycombinator.com</sub> | 2398 | [976](https://news.ycombinator.com/item?id=50927980) |
| 3 | [Own Your Phone](https://www.ownyourphone.org/) <sub>ownyourphone.org</sub> | 1671 | [477](https://news.ycombinator.com/item?id=50925154) |
| 4 | [Bill C-22's passage is a generational mistake](https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake) <sub>openmedia.org</sub> | 914 | [250](https://news.ycombinator.com/item?id=50936183) |
| 5 | [Windscribe Is Leaving Canada](https://windscribe.com/blog/windscribe-is-leaving-canada/) <sub>windscribe.com</sub> | 826 | [174](https://news.ycombinator.com/item?id=50926931) |
| 6 | [Internet Friends](https://xkcd.com/3338/) <sub>xkcd.com</sub> | 794 | [181](https://news.ycombinator.com/item?id=50924121) |
| 7 | [Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) <sub>blog.google</sub> | 720 | [328](https://news.ycombinator.com/item?id=50921547) |
| 8 | [Opus5.5 safeguards trigger when asking about Huawei GPU and local models](https://news.ycombinator.com/item?id=50933107) <sub>news.ycombinator.com</sub> | 618 | [296](https://news.ycombinator.com/item?id=50933107) |
| 9 | [Goodbye Electron: Native desktop and web on Rune](https://opencode.ai/changelog/v2.6.0) <sub>opencode.ai</sub> | 616 | [324](https://news.ycombinator.com/item?id=50936753) |
| 10 | [Opensky – Open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) <sub>github.com</sub> | 542 | [142](https://news.ycombinator.com/item?id=50920909) |
<!-- digest:end -->
