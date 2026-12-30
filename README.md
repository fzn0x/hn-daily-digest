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
### Latest: [2026-12-30](archive/2026/12/2026-12-30.md)

Top 10 of 30 stories so far, last updated 2026-12-30 06:32 UTC. **62** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) <sub>blog.google</sub> | 1622 | [810](https://news.ycombinator.com/item?id=51104011) |
| 2 | [A 26-year-old glibc bug that gives you root without a password](https://wakefield.co/research/glibc-local-privilege-escalation) <sub>wakefield.co</sub> | 962 | [394](https://news.ycombinator.com/item?id=51109070) |
| 3 | [Europe's Electricity, Live](https://380kv.eu/) <sub>380kv.eu</sub> | 653 | [274](https://news.ycombinator.com/item?id=51106419) |
| 4 | [Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s](https://github.com/simeronAI/marlin) <sub>github.com</sub> | 495 | [124](https://news.ycombinator.com/item?id=51105330) |
| 5 | [Ask HN: Best short but information dense books?](https://news.ycombinator.com/item?id=51109767) <sub>news.ycombinator.com</sub> | 462 | [338](https://news.ycombinator.com/item?id=51109767) |
| 6 | [Why is everyone making the same game?](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) <sub>hkattelu.com</sub> | 457 | [323](https://news.ycombinator.com/item?id=51110905) |
| 7 | [Japan engineer behind QR code drew inspiration from Go board games with father](https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c) <sub>mainichi.jp</sub> | 259 | [33](https://news.ycombinator.com/item?id=51106581) |
| 8 | [Small, quirky, needy: building language models from scratch \[video\]](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) <sub>media.ccc.de</sub> | 255 | [32](https://news.ycombinator.com/item?id=51106023) |
| 9 | [Happy 17th Birthday to Krebsonsecurity.com](https://krebsonsecurity.com/2026/12/happy-17th-birthday-to-krebsonsecurity-com/) <sub>krebsonsecurity.com</sub> | 225 | [19](https://news.ycombinator.com/item?id=51111927) |
| 10 | [The next wave of software innovation will come from removing layers](https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers) <sub>serce.me</sub> | 211 | [106](https://news.ycombinator.com/item?id=51105149) |
<!-- digest:end -->
