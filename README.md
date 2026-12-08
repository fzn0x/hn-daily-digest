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
### Latest: [2026-12-08](archive/2026/12/2026-12-08.md)

Top 10 of 30 stories so far, last updated 2026-12-08 04:31 UTC. **40** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Thank You HN: Six Years of Mathematics](https://news.ycombinator.com/item?id=50798828) <sub>news.ycombinator.com</sub> | 764 | [86](https://news.ycombinator.com/item?id=50798828) |
| 2 | [Critical Vulnerability Chain in TeamViewer Clients](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) <sub>teamviewer.com</sub> | 533 | [146](https://news.ycombinator.com/item?id=50793983) |
| 3 | [No Internet, No Problem: LoRa for an Off-Grid Alpine Hut](https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) <sub>jakobmaier.at</sub> | 523 | [170](https://news.ycombinator.com/item?id=50793627) |
| 4 | [They are vibecoding in the field](https://fig.blue/posts/they-are-vibecoding-in-the-field/) <sub>fig.blue</sub> | 483 | [275](https://news.ycombinator.com/item?id=50797510) |
| 5 | [Unprivileged users can hijack TCP ports on Linux kernels since 4.11](https://www.openwall.com/lists/oss-security/2026/12/07/3) <sub>openwall.com</sub> | 470 | [110](https://news.ycombinator.com/item?id=50800677) |
| 6 | [Ask HN: Is learning a waste of time?](https://news.ycombinator.com/item?id=50797973) <sub>news.ycombinator.com</sub> | 444 | [412](https://news.ycombinator.com/item?id=50797973) |
| 7 | [Tesla and SpaceX end talks over merger](https://www.ft.com/content/28e30186-b30d-43b6-bb07-c03611ba39b2) <sub>ft.com</sub> | 330 | [542](https://news.ycombinator.com/item?id=50794287) |
| 8 | [Small acts of kindness matter more than you think (2023)](https://www.vox.com/even-better/23670005/small-acts-kindness-matter-liking-gap) <sub>vox.com</sub> | 314 | [187](https://news.ycombinator.com/item?id=50797321) |
| 9 | [Cohere Transcribe 2: Open-Weight Speech Recognition](https://cohere.com/blog/transcribe-2) <sub>cohere.com</sub> | 290 | [97](https://news.ycombinator.com/item?id=50799662) |
| 10 | [Ask HN: Is AI "Skill" Irrelevant?](https://news.ycombinator.com/item?id=50796504) <sub>news.ycombinator.com</sub> | 231 | [216](https://news.ycombinator.com/item?id=50796504) |
<!-- digest:end -->
