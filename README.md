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

Top 10 of 53 stories so far, last updated 2026-12-07 13:27 UTC. **39** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Making open-source models reliable research assistants for mathematicians](https://hy.tencent.ai/research/hymath?langVersion=en) <sub>hy.tencent.ai</sub> | 940 | [327](https://news.ycombinator.com/item?id=50784883) |
| 2 | [LLM UI smells and how to avoid them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) <sub>gist.github.com</sub> | 764 | [283](https://news.ycombinator.com/item?id=50783703) |
| 3 | [Pelican Ride – a 3D ASCII pelican on a bicycle, rendered in a single <pre>](https://chetaslua.github.io/pelican-ride/) <sub>chetaslua.github.io</sub> | 581 | [127](https://news.ycombinator.com/item?id=50790743) |
| 4 | [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) <sub>hatchery.build</sub> | 575 | [178](https://news.ycombinator.com/item?id=50779419) |
| 5 | [Cracking the cryptogram in a Zürich law firm's window](https://www.dogatekin.com/blog/zurich-cryptogram/) <sub>dogatekin.com</sub> | 568 | [93](https://news.ycombinator.com/item?id=50785014) |
| 6 | [Local models are good enough now](https://www.potluria.com/blog/local-models-are-good-enough-now) <sub>potluria.com</sub> | 529 | [418](https://news.ycombinator.com/item?id=50783316) |
| 7 | [I randomly started caring about coconut water](https://natewooding.com/blog/how-i-randomly-started-caring-about-coconut-water.html) <sub>natewooding.com</sub> | 498 | [321](https://news.ycombinator.com/item?id=50716851) |
| 8 | [Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI](https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi) <sub>newrepublic.com</sub> | 474 | [280](https://news.ycombinator.com/item?id=50787332) |
| 9 | [Anonymous Lean proof of resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) <sub>math.ias.edu</sub> | 437 | [299](https://news.ycombinator.com/item?id=50790089) |
| 10 | [Hardware design rules you should never break](https://predictabledesigns.com/hardware-design-rules-never-break/) <sub>predictabledesigns.com</sub> | 380 | [106](https://news.ycombinator.com/item?id=50753954) |
<!-- digest:end -->
