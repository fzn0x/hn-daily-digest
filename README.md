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
### Latest: [2027-01-02](archive/2027/01/2027-01-02.md)

Top 10 of 43 stories so far, last updated 2027-01-02 13:49 UTC. **65** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base) <sub>river.ai</sub> | 1130 | [270](https://news.ycombinator.com/item?id=51136885) |
| 2 | [TRELLIS.3](https://microsoft.github.io/TRELLIS.3/) <sub>microsoft.github.io</sub> | 834 | [257](https://news.ycombinator.com/item?id=51148915) |
| 3 | [Stewart Brand has died](https://www.nytimes.com/2027/01/01/us/stewart-brand-dead.html) <sub>nytimes.com</sub> | 658 | [118](https://news.ycombinator.com/item?id=51155532) |
| 4 | [What if the bottleneck is software demand, not supply?](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) <sub>codemanship.wordpress.com</sub> | 648 | [555](https://news.ycombinator.com/item?id=51147917) |
| 5 | [Ask HN: What tools are you using to avoid AI lock in?](https://news.ycombinator.com/item?id=51147014) <sub>news.ycombinator.com</sub> | 628 | [547](https://news.ycombinator.com/item?id=51147014) |
| 6 | [Ask HN: What career will you switch to when AI replaces developers?](https://news.ycombinator.com/item?id=51146328) <sub>news.ycombinator.com</sub> | 490 | [987](https://news.ycombinator.com/item?id=51146328) |
| 7 | [Blood language: More sweat and tears than proper benchmarking](https://gist.github.com/fschutt/f5004ca49686f72116dcb2ee999c2fb1) <sub>gist.github.com</sub> | 448 | [165](https://news.ycombinator.com/item?id=51156787) |
| 8 | [The frustrations of Show HN in the AI age](https://timjansen.id/p/feed/post/21) <sub>timjansen.id</sub> | 421 | [247](https://news.ycombinator.com/item?id=51147905) |
| 9 | [Tell HN: Travis CI shutting down by July 2027](https://news.ycombinator.com/item?id=51150413) <sub>news.ycombinator.com</sub> | 370 | [97](https://news.ycombinator.com/item?id=51150413) |
| 10 | [2026 in LLMs: The year of tools in a loop](https://simonwillison.net/2027/Jan/1/2026-in-llms/) <sub>simonwillison.net</sub> | 332 | [165](https://news.ycombinator.com/item?id=51154827) |
<!-- digest:end -->
