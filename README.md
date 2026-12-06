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
### Latest: [2026-12-06](archive/2026/12/2026-12-06.md)

Top 10 of 66 stories so far, last updated 2026-12-06 20:34 UTC. **38** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Your Attention Costs $100k](https://tornikeo.com/your-attention-costs-100k/) <sub>tornikeo.com</sub> | 1163 | [478](https://news.ycombinator.com/item?id=50772169) |
| 2 | [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography) <sub>anthropic.com</sub> | 1126 | [751](https://news.ycombinator.com/item?id=50775641) |
| 3 | [Making Open-Source Models Reliable Research Assistants for Mathematicians](https://hy.tencent.ai/research/hymath?langVersion=en) <sub>hy.tencent.ai</sub> | 599 | [226](https://news.ycombinator.com/item?id=50784883) |
| 4 | [OpenSSH: "switch default key type generated to ECDSA NISTP384"](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) <sub>github.com</sub> | 559 | [285](https://news.ycombinator.com/item?id=50772977) |
| 5 | [Owls in Towels](https://owlsintowels.org/) <sub>owlsintowels.org</sub> | 506 | [50](https://news.ycombinator.com/item?id=50761662) |
| 6 | [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) <sub>hatchery.build</sub> | 504 | [153](https://news.ycombinator.com/item?id=50779419) |
| 7 | [OpenBridge, a modern standard for industrial UIs](https://www.openbridge.no) <sub>openbridge.no</sub> | 472 | [110](https://news.ycombinator.com/item?id=50778049) |
| 8 | [LLM UI Smells and How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) <sub>gist.github.com</sub> | 460 | [209](https://news.ycombinator.com/item?id=50783703) |
| 9 | [Snakes can cartwheel, hilarious new slow-motion footage shows](https://www.sciencefocus.com/news/snakes-cartwheel-footage) <sub>sciencefocus.com</sub> | 436 | [74](https://news.ycombinator.com/item?id=50722008) |
| 10 | [The need for at least a third mobile OS option](https://blog.ovalerio.net/archives/3359) <sub>blog.ovalerio.net</sub> | 432 | [388](https://news.ycombinator.com/item?id=50776982) |
<!-- digest:end -->
