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

Top 10 of 60 stories so far, last updated 2026-12-11 23:39 UTC. **43** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Dario Amodei wants to destroy open LLMs through the TRACE Act?](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants) <sub>impidev.substack.com</sub> | 1741 | [860](https://news.ycombinator.com/item?id=50852005) |
| 2 | [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) <sub>openai.com</sub> | 933 | [531](https://news.ycombinator.com/item?id=50857431) |
| 3 | [OpenFace – A permanent archive for open-source AI models](https://openface.co/) <sub>openface.co</sub> | 838 | [168](https://news.ycombinator.com/item?id=50850418) |
| 4 | [Worst Car Rental Ever](http://blog.rongarret.info/2026/12/worst-car-rental-ever.html) <sub>blog.rongarret.info</sub> | 623 | [359](https://news.ycombinator.com/item?id=50843242) |
| 5 | [GitLab pushes a prompt injection to every instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) <sub>blog.dera.page</sub> | 538 | [298](https://news.ycombinator.com/item?id=50843712) |
| 6 | [Evangelion UI](https://www.ff.bio/ui/evangelion) <sub>ff.bio</sub> | 500 | [107](https://news.ycombinator.com/item?id=50842081) |
| 7 | [Private equity is making pet care worse, vets and owners say](https://www.berkeleyside.org/2026/12/07/private-equity-veterinarian-pet-care) <sub>berkeleyside.org</sub> | 492 | [353](https://news.ycombinator.com/item?id=50842022) |
| 8 | [Gemini Transcribe 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) <sub>blog.google</sub> | 470 | [256](https://news.ycombinator.com/item?id=50841026) |
| 9 | [Attention really is all you need](https://nickalexander.org/attention-really-is-all-you-need.html) <sub>nickalexander.org</sub> | 464 | [171](https://news.ycombinator.com/item?id=50843521) |
| 10 | [Compromising Global Passport, Visa and Immigration Systems](https://eaton-works.com/2026/12/10/god-mode-at-the-border/) <sub>eaton-works.com</sub> | 459 | [160](https://news.ycombinator.com/item?id=50850084) |
<!-- digest:end -->
