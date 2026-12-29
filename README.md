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
### Latest: [2026-12-29](archive/2026/12/2026-12-29.md)

Top 10 of 30 stories so far, last updated 2026-12-29 07:08 UTC. **61** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Time to DeClaude](https://de-claude.net/) <sub>de-claude.net</sub> | 1562 | [341](https://news.ycombinator.com/item?id=51093837) |
| 2 | [US launches airstrikes on Cuba](https://apnews.com/article/cuba-us-attack-31f06da8fbbb543007301cf1b18bf8d1) <sub>apnews.com</sub> | 1002 | [2139](https://news.ycombinator.com/item?id=51083354) |
| 3 | [Check if Claude Desktop's hidden device check ran on your computer](https://github.com/LayoutXML/Umber-Finch-check) <sub>github.com</sub> | 885 | [305](https://news.ycombinator.com/item?id=51093851) |
| 4 | [Claymation with Three.js](https://github.com/fournarin/claymation) <sub>github.com</sub> | 780 | [134](https://news.ycombinator.com/item?id=51090336) |
| 5 | [Linux man-pages are no longer maintained due to lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) <sub>lwn.net</sub> | 742 | [355](https://news.ycombinator.com/item?id=51093501) |
| 6 | [Major breach of Ansible's official registry](https://lava.security/blog/ansible-galaxy-compromise) <sub>lava.security</sub> | 533 | [138](https://news.ycombinator.com/item?id=51090466) |
| 7 | [The Mind of a DeepSeek Engineer](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) <sub>fredgao.com</sub> | 482 | [247](https://news.ycombinator.com/item?id=51093131) |
| 8 | [What will enter the public domain in 2027?](https://publicdomainreview.org/features/entering-the-public-domain/2027/) <sub>publicdomainreview.org</sub> | 404 | [121](https://news.ycombinator.com/item?id=51092981) |
| 9 | [Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) <sub>support.claude.com</sub> | 395 | [269](https://news.ycombinator.com/item?id=51097445) |
| 10 | [QBasically](https://www.qbasically.com/) <sub>qbasically.com</sub> | 251 | [97](https://news.ycombinator.com/item?id=51089265) |
<!-- digest:end -->
