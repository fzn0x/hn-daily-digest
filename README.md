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
### Latest: [2026-12-11](archive/2026/12/2026-12-11.md)

Top 10 of 30 stories so far, last updated 2026-12-11 05:59 UTC. **43** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Worst Car Rental Ever](http://blog.rongarret.info/2026/12/worst-car-rental-ever.html) <sub>blog.rongarret.info</sub> | 623 | [359](https://news.ycombinator.com/item?id=50843242) |
| 2 | [GitLab pushes a prompt injection to every instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) <sub>blog.dera.page</sub> | 538 | [298](https://news.ycombinator.com/item?id=50843712) |
| 3 | [Evangelion UI](https://www.ff.bio/ui/evangelion) <sub>ff.bio</sub> | 500 | [107](https://news.ycombinator.com/item?id=50842081) |
| 4 | [Private equity is making pet care worse, vets and owners say](https://www.berkeleyside.org/2026/12/07/private-equity-veterinarian-pet-care) <sub>berkeleyside.org</sub> | 492 | [353](https://news.ycombinator.com/item?id=50842022) |
| 5 | [Gemini Transcribe 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) <sub>blog.google</sub> | 470 | [256](https://news.ycombinator.com/item?id=50841026) |
| 6 | [Attention really is all you need](https://nickalexander.org/attention-really-is-all-you-need.html) <sub>nickalexander.org</sub> | 464 | [171](https://news.ycombinator.com/item?id=50843521) |
| 7 | [US govt and frontier AI labs plotting to quickly kill off open-weight AI models](https://twitter.com/franzbruckhoff/status/2130839147124519241) <sub>twitter.com</sub> | 339 | [147](https://news.ycombinator.com/item?id=50847856) |
| 8 | [Bring back netbooks please](https://jetgirl.art/bring-back-netbooks-please/) <sub>jetgirl.art</sub> | 301 | [325](https://news.ycombinator.com/item?id=50844197) |
| 9 | [AlphaFold Kinome: Mapping the internal wiring of the cell](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) <sub>deepmind.google</sub> | 285 | [46](https://news.ycombinator.com/item?id=50838361) |
| 10 | [The vulnerability flood is 40 years of technical debt \[pdf\]](https://spaf.cerias.purdue.edu/pers/Spafford-DontBlameTheAuditor-preprint.pdf) <sub>spaf.cerias.purdue.edu</sub> | 280 | [191](https://news.ycombinator.com/item?id=50842801) |
<!-- digest:end -->
