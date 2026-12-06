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

Top 10 of 30 stories so far, last updated 2026-12-06 02:30 UTC. **38** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Your Attention Costs $100k](https://tornikeo.com/your-attention-costs-100k/) <sub>tornikeo.com</sub> | 1050 | [442](https://news.ycombinator.com/item?id=50772169) |
| 2 | [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography) <sub>anthropic.com</sub> | 925 | [669](https://news.ycombinator.com/item?id=50775641) |
| 3 | [OpenSSH: "switch default key type generated to ECDSA NISTP384"](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) <sub>github.com</sub> | 559 | [285](https://news.ycombinator.com/item?id=50772977) |
| 4 | [Mistral Vibe: The coding agent for chonky codebases](https://mistral.ai/products/vibe/) <sub>mistral.ai</sub> | 337 | [119](https://news.ycombinator.com/item?id=50774578) |
| 5 | [Anthropic is not living up to its ideals](https://www.lesswrong.com/posts/Drj97tmuiWF3e9Xya/anthropic-is-not-living-up-to-its-ideals) <sub>lesswrong.com</sub> | 296 | [195](https://news.ycombinator.com/item?id=50777628) |
| 6 | [RSS Still Works](https://toolbox.rss.here.now/) <sub>toolbox.rss.here.now</sub> | 257 | [86](https://news.ycombinator.com/item?id=50778105) |
| 7 | [Why not rewrite ESLint in Rust?](https://github.com/eslint/eslint/discussions/21626) <sub>github.com</sub> | 239 | [216](https://news.ycombinator.com/item?id=50773224) |
| 8 | [Yes, P-256 is probably cooked](https://www.int08h.com/post/how-cooked-are-your-keys/) <sub>int08h.com</sub> | 230 | [114](https://news.ycombinator.com/item?id=50775795) |
| 9 | [OpenBridge, a modern standard for industrial UIs](https://www.openbridge.no) <sub>openbridge.no</sub> | 204 | [36](https://news.ycombinator.com/item?id=50778049) |
| 10 | [DKIM was introduced at a unlucky time; or, happy 20 years of CVE-2008-0166](https://dreamstation.systems/personal/dkimdebian.html) <sub>dreamstation.systems</sub> | 179 | [28](https://news.ycombinator.com/item?id=50776787) |
<!-- digest:end -->
