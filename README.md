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
### Latest: [2026-12-22](archive/2026/12/2026-12-22.md)

Top 10 of 30 stories so far, last updated 2026-12-22 00:36 UTC. **54** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) <sub>anthropic.com</sub> | 917 | [1087](https://news.ycombinator.com/item?id=50995718) |
| 2 | [Pi Roam](https://pi.dev/roam) <sub>pi.dev</sub> | 669 | [196](https://news.ycombinator.com/item?id=50993391) |
| 3 | [Don't cancel your subscriptions, open-source your traces](https://www.jonat.li/writing/share-your-traces) <sub>jonat.li</sub> | 530 | [127](https://news.ycombinator.com/item?id=50997088) |
| 4 | [OpenAI Voyager](https://openai.com/index/voyager/) <sub>openai.com</sub> | 519 | [385](https://news.ycombinator.com/item?id=50990681) |
| 5 | [Google Antigravity on Android and iOS](https://antigravity.google/blog/antigravity-mobile/) <sub>antigravity.google</sub> | 347 | [119](https://news.ycombinator.com/item?id=50994007) |
| 6 | [Upload your agent logs to accelerate open-source LLM research](https://commontraces.org/) <sub>commontraces.org</sub> | 346 | [40](https://news.ycombinator.com/item?id=50996047) |
| 7 | [GPT‑Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics/) <sub>openai.com</sub> | 325 | [149](https://news.ycombinator.com/item?id=50990663) |
| 8 | [Opus 5.6 can't write a tokenizer](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) <sub>claude.ai</sub> | 319 | [80](https://news.ycombinator.com/item?id=50999227) |
| 9 | [Brain adapts to robotic 'Third Thumb' almost instantly, study finds](https://www.cam.ac.uk/research/news/brain-adapts-to-robotic-third-thumb-almost-instantly-study-finds) <sub>cam.ac.uk</sub> | 314 | [120](https://news.ycombinator.com/item?id=50989948) |
| 10 | [4k malicious agent skills on skills.sh deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) <sub>research.jfrog.com</sub> | 265 | [83](https://news.ycombinator.com/item?id=50992330) |
<!-- digest:end -->
