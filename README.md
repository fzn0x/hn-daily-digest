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

Top 10 of 50 stories so far, last updated 2026-12-17 13:11 UTC. **49** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [The end of Anna's Archive](https://annas-archive.gl/) <sub>annas-archive.gl</sub> | 3442 | [846](https://news.ycombinator.com/item?id=50924202) |
| 2 | [Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving](https://news.ycombinator.com/item?id=50927980) <sub>news.ycombinator.com</sub> | 1864 | [727](https://news.ycombinator.com/item?id=50927980) |
| 3 | [Own Your Phone](https://www.ownyourphone.org/) <sub>ownyourphone.org</sub> | 1391 | [382](https://news.ycombinator.com/item?id=50925154) |
| 4 | [Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) <sub>blog.google</sub> | 720 | [328](https://news.ycombinator.com/item?id=50921547) |
| 5 | [Windscribe Is Leaving Canada](https://windscribe.com/blog/windscribe-is-leaving-canada/) <sub>windscribe.com</sub> | 551 | [117](https://news.ycombinator.com/item?id=50926931) |
| 6 | [Opensky – Open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) <sub>github.com</sub> | 542 | [142](https://news.ycombinator.com/item?id=50920909) |
| 7 | [AI undermines decades of research on effective problem solving](https://www.fast.ai/posts/2026-12-09-problem-finding/) <sub>fast.ai</sub> | 538 | [224](https://news.ycombinator.com/item?id=50921804) |
| 8 | [Allstate has been attacked almost continuously by AI tools](https://www.allstate.com/serviceupdate) <sub>allstate.com</sub> | 516 | [385](https://news.ycombinator.com/item?id=50921788) |
| 9 | [Tapping Don't Allow did not stop an app from accessing camera in iOS](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) <sub>dbg.re</sub> | 507 | [136](https://news.ycombinator.com/item?id=50924548) |
| 10 | [Linux privilege escalation on every kernel from v4.20](https://seclists.org/oss-sec/2026/q4/1214) <sub>seclists.org</sub> | 496 | [196](https://news.ycombinator.com/item?id=50928210) |
<!-- digest:end -->
