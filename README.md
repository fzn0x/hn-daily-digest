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

Top 10 of 39 stories so far, last updated 2026-12-26 10:07 UTC. **58** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Open-source AI backers are organizing for a Washington fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight) <sub>semafor.com</sub> | 1934 | [699](https://news.ycombinator.com/item?id=51027595) |
| 2 | [Shellvetica](https://eieio.games/shellvetica/) <sub>eieio.games</sub> | 1456 | [168](https://news.ycombinator.com/item?id=51025885) |
| 3 | [Freenet 1.0](https://freenet.org/about/news/freenet-1-0/) <sub>freenet.org</sub> | 1121 | [377](https://news.ycombinator.com/item?id=51052051) |
| 4 | [The Grug Brained Developer (2022)](https://grugbrain.dev/) <sub>grugbrain.dev</sub> | 662 | [206](https://news.ycombinator.com/item?id=51049398) |
| 5 | [Found a backdoor on my NixOS laptop](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) <sub>discourse.nixos.org</sub> | 602 | [470](https://news.ycombinator.com/item?id=51050196) |
| 6 | [End of an Era](https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era) <sub>highcaffeinecontent.com</sub> | 423 | [359](https://news.ycombinator.com/item?id=51054158) |
| 7 | [Ask HN: What fiction books have you been reading in 2026?](https://news.ycombinator.com/item?id=51053147) <sub>news.ycombinator.com</sub> | 415 | [645](https://news.ycombinator.com/item?id=51053147) |
| 8 | [Anthropic employee confirms Opus 5.6's paranoia about rules and guardrails](https://twitter.com/_sholtodouglas/status/2136543791209455758) <sub>twitter.com</sub> | 376 | [240](https://news.ycombinator.com/item?id=51053188) |
| 9 | [Inference Cooperative](https://docs.inference.coop/) <sub>docs.inference.coop</sub> | 372 | [124](https://news.ycombinator.com/item?id=51050669) |
| 10 | [Ask HN: Does Anthropic use opted-out Claude traces to build RL environments?](https://news.ycombinator.com/item?id=51050528) <sub>news.ycombinator.com</sub> | 309 | [212](https://news.ycombinator.com/item?id=51050528) |
<!-- digest:end -->
