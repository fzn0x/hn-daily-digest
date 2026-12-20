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

Top 10 of 30 stories so far, last updated 2026-12-20 05:00 UTC. **52** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Anthropic is becoming one of the greatest threats to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497) <sub>twitter.com</sub> | 2187 | [758](https://news.ycombinator.com/item?id=50965083) |
| 2 | [MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc) <sub>github.com</sub> | 1773 | [425](https://news.ycombinator.com/item?id=50966598) |
| 3 | [Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code](https://news.ycombinator.com/item?id=50968353) <sub>news.ycombinator.com</sub> | 1248 | [407](https://news.ycombinator.com/item?id=50968353) |
| 4 | [Don't pay Claude API rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) <sub>lukasschwab.me</sub> | 578 | [274](https://news.ycombinator.com/item?id=50971112) |
| 5 | [Tell HN: LinkedIn is resorting to fraud to sell premium](https://news.ycombinator.com/item?id=50968901) <sub>news.ycombinator.com</sub> | 530 | [96](https://news.ycombinator.com/item?id=50968901) |
| 6 | [1Password to stop using Linux devices after fake job interview led to breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) <sub>theregister.com</sub> | 315 | [282](https://news.ycombinator.com/item?id=50965782) |
| 7 | [What code looks like when you're blind](https://quin.fyi/posts/what-code-looks-like.html) <sub>quin.fyi</sub> | 278 | [38](https://news.ycombinator.com/item?id=50965110) |
| 8 | [Woman experienced 'hibernation-like' state in winter for more than 30 years](https://www.theguardian.com/science/2026/dec/18/woman-hibernation-syndrome-winter) <sub>theguardian.com</sub> | 246 | [125](https://news.ycombinator.com/item?id=50961166) |
| 9 | [City Wikis could make the internet kinda fun again](https://weirdgloop.org/blog/i-think-city-wikis-could-make-the-internet-kinda-fun-again) <sub>weirdgloop.org</sub> | 225 | [64](https://news.ycombinator.com/item?id=50955613) |
| 10 | [ADHD Simulator](https://www.straitstimes.com/multimedia/graphics/2026/12/how-adhd-feels/index.html) <sub>straitstimes.com</sub> | 211 | [123](https://news.ycombinator.com/item?id=50918178) |
<!-- digest:end -->
