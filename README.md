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
### Latest: [2026-11-30](archive/2026/11/2026-11-30.md)

Top 10 of 44 stories so far, last updated 2026-11-30 08:40 UTC. **32** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Why I can't sell you a €1 email inbox](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) <sub>jannis.io</sub> | 810 | [347](https://news.ycombinator.com/item?id=50690685) |
| 2 | [Google Antigravity ACP using "custom-agent" consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) <sub>github.com</sub> | 585 | [291](https://news.ycombinator.com/item?id=50686688) |
| 3 | [Banned from Google?](https://bannedfromgoogle.com/) <sub>bannedfromgoogle.com</sub> | 517 | [261](https://news.ycombinator.com/item?id=50693315) |
| 4 | [Anthropic has made a major breakthrough in theoretical cryptanalysis](https://twitter.com/AndrewCurran_/status/2127127873802911864) <sub>twitter.com</sub> | 412 | [362](https://news.ycombinator.com/item?id=50691466) |
| 5 | [If you want failover to work well, use it often](https://bencane.com/posts/2026-11-25-failover-often/) <sub>bencane.com</sub> | 396 | [89](https://news.ycombinator.com/item?id=50689816) |
| 6 | [The Math Behind Counter-Strike Surfing](https://healeycodes.com/the-math-behind-counter-strike-surfing) <sub>healeycodes.com</sub> | 368 | [61](https://news.ycombinator.com/item?id=50665337) |
| 7 | [Your family should have a shared two-factor authentication code](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/) <sub>shkspr.mobi</sub> | 336 | [117](https://news.ycombinator.com/item?id=50687538) |
| 8 | [Claude and I found a dwarf planet candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) <sub>joshuawolk.com</sub> | 332 | [137](https://news.ycombinator.com/item?id=50693649) |
| 9 | [Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) <sub>torrentfreak.com</sub> | 290 | [81](https://news.ycombinator.com/item?id=50689389) |
| 10 | ["This message has been on the screen for almost two hours now."](https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/) <sub>unsung.aresluna.org</sub> | 269 | [165](https://news.ycombinator.com/item?id=50680841) |
<!-- digest:end -->
