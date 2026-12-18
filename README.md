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
### Latest: [2026-12-18](archive/2026/12/2026-12-18.md)

Top 10 of 30 stories so far, last updated 2026-12-18 00:38 UTC. **50** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Own Your Phone](https://www.ownyourphone.org/) <sub>ownyourphone.org</sub> | 1734 | [499](https://news.ycombinator.com/item?id=50925154) |
| 2 | [Internet Friends](https://xkcd.com/3338/) <sub>xkcd.com</sub> | 1714 | [345](https://news.ycombinator.com/item?id=50924121) |
| 3 | [Bill C-22's passage is a generational mistake](https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake) <sub>openmedia.org</sub> | 1218 | [345](https://news.ycombinator.com/item?id=50936183) |
| 4 | [Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/) <sub>mistral.ai</sub> | 884 | [241](https://news.ycombinator.com/item?id=50940325) |
| 5 | [Goodbye Electron: Native desktop and web on Rune](https://opencode.ai/changelog/v2.6.0) <sub>opencode.ai</sub> | 788 | [451](https://news.ycombinator.com/item?id=50936753) |
| 6 | [Tell HN: Opus5.5 safeguards trigger when asking about Huawei GPU, local models](https://news.ycombinator.com/item?id=50933107) <sub>news.ycombinator.com</sub> | 695 | [322](https://news.ycombinator.com/item?id=50933107) |
| 7 | [Ask HN: Google disabled my company's billing mail out of the blue](https://news.ycombinator.com/item?id=50936177) <sub>news.ycombinator.com</sub> | 617 | [235](https://news.ycombinator.com/item?id=50936177) |
| 8 | [Claude Conjectures](https://www.anthropic.com/conjectures) <sub>anthropic.com</sub> | 454 | [262](https://news.ycombinator.com/item?id=50938868) |
| 9 | [Reflections on xkcd's “Internet Friends”](https://www.standingpad.org/posts/2026/12/reflections-on-xkcd-s-internet-friends/) <sub>standingpad.org</sub> | 405 | [293](https://news.ycombinator.com/item?id=50931374) |
| 10 | [Unshredding the Epstein Files](https://thijs.net/posts/epstein-files-unshredded) <sub>thijs.net</sub> | 374 | [123](https://news.ycombinator.com/item?id=50930817) |
<!-- digest:end -->
