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
### Latest: [2026-11-29](archive/2026/11/2026-11-29.md)

Top 10 of 53 stories so far, last updated 2026-11-29 17:56 UTC. **31** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Audible removes download option for purchased audiobooks](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks) <sub>consumerrights.wiki</sub> | 1286 | [479](https://news.ycombinator.com/item?id=50676723) |
| 2 | [Does Task Framing Change How Claude Code Works? A Preliminary Study](https://xinyadu.github.io/blog/claude-code-sabotage.html) <sub>xinyadu.github.io</sub> | 961 | [375](https://news.ycombinator.com/item?id=50676390) |
| 3 | [Silently degrading the model's capabilities is sabotage](https://twitter.com/TimSweeneyEpic/status/2126682647862862063) <sub>twitter.com</sub> | 788 | [319](https://news.ycombinator.com/item?id=50678901) |
| 4 | [Gmail "Send as" ends January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) <sub>emailfa.st</sub> | 548 | [292](https://news.ycombinator.com/item?id=50681509) |
| 5 | [Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) <sub>tinysfo.com</sub> | 540 | [163](https://news.ycombinator.com/item?id=50681616) |
| 6 | [Google Antigravity ACP using "custom-agent" consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) <sub>github.com</sub> | 466 | [226](https://news.ycombinator.com/item?id=50686688) |
| 7 | [Attention Kmart shoppers – music played over the store PA](https://www.attentionshoppers.net/) <sub>attentionshoppers.net</sub> | 435 | [128](https://news.ycombinator.com/item?id=50684400) |
| 8 | [PocketBase has moved off GitHub](https://github.com/pocketbase/pocketbase/issues/7872) <sub>github.com</sub> | 382 | [208](https://news.ycombinator.com/item?id=50682659) |
| 9 | [The importance of understanding what the fuck is going on](https://blog.jsbarretto.com/post/understanding) <sub>blog.jsbarretto.com</sub> | 310 | [186](https://news.ycombinator.com/item?id=50682381) |
| 10 | [Computer Disease (2020)](https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/) <sub>blog.adafruit.com</sub> | 233 | [89](https://news.ycombinator.com/item?id=50679708) |
<!-- digest:end -->
