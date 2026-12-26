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

Top 10 of 77 stories so far, last updated 2026-12-26 21:57 UTC. **58** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Open-source AI backers are organizing for a Washington fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight) <sub>semafor.com</sub> | 1934 | [699](https://news.ycombinator.com/item?id=51027595) |
| 2 | [Shellvetica](https://eieio.games/shellvetica/) <sub>eieio.games</sub> | 1456 | [168](https://news.ycombinator.com/item?id=51025885) |
| 3 | [Freenet 1.0](https://freenet.org/about/news/freenet-1-0/) <sub>freenet.org</sub> | 1331 | [488](https://news.ycombinator.com/item?id=51052051) |
| 4 | [Tell HN: Everyone is building something and no one is using anything](https://news.ycombinator.com/item?id=51061881) <sub>news.ycombinator.com</sub> | 1016 | [745](https://news.ycombinator.com/item?id=51061881) |
| 5 | [End of an Era](https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era) <sub>highcaffeinecontent.com</sub> | 830 | [699](https://news.ycombinator.com/item?id=51054158) |
| 6 | [The Grug Brained Developer (2022)](https://grugbrain.dev/) <sub>grugbrain.dev</sub> | 723 | [222](https://news.ycombinator.com/item?id=51049398) |
| 7 | [Found a backdoor on my NixOS laptop](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) <sub>discourse.nixos.org</sub> | 602 | [470](https://news.ycombinator.com/item?id=51050196) |
| 8 | [Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap) <sub>epoch.ai</sub> | 588 | [241](https://news.ycombinator.com/item?id=51062875) |
| 9 | [Ask HN: What fiction books have you been reading in 2026?](https://news.ycombinator.com/item?id=51053147) <sub>news.ycombinator.com</sub> | 559 | [816](https://news.ycombinator.com/item?id=51053147) |
| 10 | [If using Opus 5.6, check your projects and skills with a different provider](https://www.reddit.com/r/claude/comments/1ytw0ew/warning_if_you_have_been_using_opus_56_check_your/) <sub>reddit.com</sub> | 439 | [209](https://news.ycombinator.com/item?id=51062162) |
<!-- digest:end -->
