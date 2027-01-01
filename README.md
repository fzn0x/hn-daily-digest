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
### Latest: [2027-01-01](archive/2027/01/2027-01-01.md)

Top 10 of 77 stories so far, last updated 2027-01-01 23:42 UTC. **64** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base) <sub>river.ai</sub> | 1002 | [253](https://news.ycombinator.com/item?id=51136885) |
| 2 | [Codex Desktop sends raw Git diffs to analytics with analytics disabled](https://github.com/openai/codex/issues/71902) <sub>github.com</sub> | 947 | [237](https://news.ycombinator.com/item?id=51143884) |
| 3 | [The Last Shelf – A Project to Decentralize Anna's Archive](https://thelastshelf.org/) <sub>thelastshelf.org</sub> | 920 | [203](https://news.ycombinator.com/item?id=51137492) |
| 4 | [Grok 5](https://spacexsi.com/news/grok-5) <sub>spacexsi.com</sub> | 896 | [637](https://news.ycombinator.com/item?id=51138528) |
| 5 | [Tell HN: Opus 5.5 is aggressively checking licenses](https://news.ycombinator.com/item?id=51139671) <sub>news.ycombinator.com</sub> | 859 | [599](https://news.ycombinator.com/item?id=51139671) |
| 6 | [localhost has automatic subdomains](https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/) <sub>charemza.name</sub> | 833 | [191](https://news.ycombinator.com/item?id=51146184) |
| 7 | [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) <sub>github.com</sub> | 814 | [601](https://news.ycombinator.com/item?id=51134890) |
| 8 | [TRELLIS.3](https://microsoft.github.io/TRELLIS.3/) <sub>microsoft.github.io</sub> | 616 | [207](https://news.ycombinator.com/item?id=51148915) |
| 9 | [Dow dumped record amount of likely cancer-causing toxin into Mississippi River](https://floodlightnews.org/dow-dioxane-mississippi-river-louisiana/) <sub>floodlightnews.org</sub> | 469 | [155](https://news.ycombinator.com/item?id=51143406) |
| 10 | [What if the bottleneck is software demand, not supply?](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) <sub>codemanship.wordpress.com</sub> | 417 | [419](https://news.ycombinator.com/item?id=51147917) |
<!-- digest:end -->
