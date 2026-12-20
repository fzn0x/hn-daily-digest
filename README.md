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
### Latest: [2026-12-20](archive/2026/12/2026-12-20.md)

Top 10 of 42 stories so far, last updated 2026-12-20 12:21 UTC. **52** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Anthropic is becoming one of the greatest threats to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497) <sub>twitter.com</sub> | 2529 | [855](https://news.ycombinator.com/item?id=50965083) |
| 2 | [MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc) <sub>github.com</sub> | 1958 | [456](https://news.ycombinator.com/item?id=50966598) |
| 3 | [Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code](https://news.ycombinator.com/item?id=50968353) <sub>news.ycombinator.com</sub> | 1538 | [476](https://news.ycombinator.com/item?id=50968353) |
| 4 | [Don't pay Claude API rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) <sub>lukasschwab.me</sub> | 816 | [379](https://news.ycombinator.com/item?id=50971112) |
| 5 | [Tell HN: LinkedIn is resorting to fraud to sell premium](https://news.ycombinator.com/item?id=50968901) <sub>news.ycombinator.com</sub> | 530 | [96](https://news.ycombinator.com/item?id=50968901) |
| 6 | [Cheapest/Fastest Uncensored DeepSeek v4.1 1214 Flash – 812 token/s](https://compute.cheap/models/deepseek-v4-1-flash) <sub>compute.cheap</sub> | 455 | [209](https://news.ycombinator.com/item?id=50972876) |
| 7 | [What code looks like when you're blind](https://quin.fyi/posts/what-code-looks-like.html) <sub>quin.fyi</sub> | 398 | [46](https://news.ycombinator.com/item?id=50965110) |
| 8 | [1Password to stop using Linux devices after fake job interview led to breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) <sub>theregister.com</sub> | 387 | [356](https://news.ycombinator.com/item?id=50965782) |
| 9 | [Woman experienced 'hibernation-like' state in winter for more than 30 years](https://www.theguardian.com/science/2026/dec/18/woman-hibernation-syndrome-winter) <sub>theguardian.com</sub> | 359 | [185](https://news.ycombinator.com/item?id=50961166) |
| 10 | [Claudnt: A chatbot that refuses every request](https://www.daniellitt.com/research-preview/) <sub>daniellitt.com</sub> | 332 | [58](https://news.ycombinator.com/item?id=50972693) |
<!-- digest:end -->
