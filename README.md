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
### Latest: [2026-12-07](archive/2026/12/2026-12-07.md)

Top 10 of 30 stories so far, last updated 2026-12-07 02:34 UTC. **39** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Making open-source models reliable research assistants for mathematicians](https://hy.tencent.ai/research/hymath?langVersion=en) <sub>hy.tencent.ai</sub> | 794 | [290](https://news.ycombinator.com/item?id=50784883) |
| 2 | [LLM UI smells and how to avoid them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) <sub>gist.github.com</sub> | 764 | [283](https://news.ycombinator.com/item?id=50783703) |
| 3 | [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) <sub>hatchery.build</sub> | 575 | [178](https://news.ycombinator.com/item?id=50779419) |
| 4 | [Local models are good enough now](https://www.potluria.com/blog/local-models-are-good-enough-now) <sub>potluria.com</sub> | 529 | [418](https://news.ycombinator.com/item?id=50783316) |
| 5 | [Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI](https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi) <sub>newrepublic.com</sub> | 474 | [280](https://news.ycombinator.com/item?id=50787332) |
| 6 | [Cracking the cryptogram in a Zürich law firm's window](https://www.dogatekin.com/blog/zurich-cryptogram/) <sub>dogatekin.com</sub> | 437 | [73](https://news.ycombinator.com/item?id=50785014) |
| 7 | [I randomly started caring about coconut water](https://natewooding.com/blog/how-i-randomly-started-caring-about-coconut-water.html) <sub>natewooding.com</sub> | 337 | [215](https://news.ycombinator.com/item?id=50716851) |
| 8 | [How Hot Are Mitochondria?](https://matthewleighton.substack.com/p/how-hot-are-mitochondria) <sub>matthewleighton.substack.com</sub> | 310 | [120](https://news.ycombinator.com/item?id=50716565) |
| 9 | [Mt. Gox still hasn't finished paying creditors, 12 years on](https://blog.everstrike.io/mt-gox-repayment-timeline/) <sub>blog.everstrike.io</sub> | 265 | [181](https://news.ycombinator.com/item?id=50784058) |
| 10 | [How fast can you break an elliptic curve?](https://ecdlp.live/) <sub>ecdlp.live</sub> | 229 | [69](https://news.ycombinator.com/item?id=50785772) |
<!-- digest:end -->
