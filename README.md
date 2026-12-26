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
### Latest: [2026-12-26](archive/2026/12/2026-12-26.md)

Top 10 of 30 stories so far, last updated 2026-12-26 01:11 UTC. **58** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Freenet 1.0](https://freenet.org/about/news/freenet-1-0/) <sub>freenet.org</sub> | 694 | [231](https://news.ycombinator.com/item?id=51052051) |
| 2 | [The Grug Brained Developer (2022)](https://grugbrain.dev/) <sub>grugbrain.dev</sub> | 572 | [188](https://news.ycombinator.com/item?id=51049398) |
| 3 | [Found a backdoor on my NixOS laptop](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) <sub>discourse.nixos.org</sub> | 511 | [392](https://news.ycombinator.com/item?id=51050196) |
| 4 | [Inference Cooperative](https://docs.inference.coop/) <sub>docs.inference.coop</sub> | 285 | [109](https://news.ycombinator.com/item?id=51050669) |
| 5 | [Ask HN: Does Anthropic use opted-out Claude traces to build RL environments?](https://news.ycombinator.com/item?id=51050528) <sub>news.ycombinator.com</sub> | 252 | [167](https://news.ycombinator.com/item?id=51050528) |
| 6 | [Anthropic employee confirms Opus 5.6's paranoia about rules and guardrails](https://twitter.com/_sholtodouglas/status/2136543791209455758) <sub>twitter.com</sub> | 183 | [116](https://news.ycombinator.com/item?id=51053188) |
| 7 | [Jev 1.16](https://typesafe.ai/blog/jev-1-16) <sub>typesafe.ai</sub> | 145 | [79](https://news.ycombinator.com/item?id=51052794) |
| 8 | [Ask HN: Christmas HN Edition?](https://news.ycombinator.com/item?id=51050983) <sub>news.ycombinator.com</sub> | 142 | [56](https://news.ycombinator.com/item?id=51050983) |
| 9 | [Ask HN: What fiction books have you been reading in 2026?](https://news.ycombinator.com/item?id=51053147) <sub>news.ycombinator.com</sub> | 134 | [280](https://news.ycombinator.com/item?id=51053147) |
| 10 | [Ladybird 2026.52.0 (alpha); password manager improvements, among others](https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.52.0) <sub>github.com</sub> | 128 | [45](https://news.ycombinator.com/item?id=51049698) |
<!-- digest:end -->
