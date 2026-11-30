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

Top 10 of 30 stories so far, last updated 2026-11-30 00:21 UTC. **32** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Why I can't sell you a €1 email inbox](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) <sub>jannis.io</sub> | 621 | [301](https://news.ycombinator.com/item?id=50690685) |
| 2 | [Google Antigravity ACP using "custom-agent" consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) <sub>github.com</sub> | 585 | [291](https://news.ycombinator.com/item?id=50686688) |
| 3 | [Your family should have a shared two-factor authentication code](https://shkspr.mobi/blog/2026/11/your-family-should-have-a-shared-two-factor-authentication-code/) <sub>shkspr.mobi</sub> | 336 | [117](https://news.ycombinator.com/item?id=50687538) |
| 4 | [Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) <sub>torrentfreak.com</sub> | 290 | [81](https://news.ycombinator.com/item?id=50689389) |
| 5 | [The Math Behind Counter-Strike Surfing](https://healeycodes.com/the-math-behind-counter-strike-surfing) <sub>healeycodes.com</sub> | 271 | [43](https://news.ycombinator.com/item?id=50665337) |
| 6 | [If you want failover to work well, use it often](https://bencane.com/posts/2026-11-25-failover-often/) <sub>bencane.com</sub> | 270 | [68](https://news.ycombinator.com/item?id=50689816) |
| 7 | [MIT cryptography workshop had a panel on "Understanding the Anthropic results"](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3) <sub>github.com</sub> | 257 | [150](https://news.ycombinator.com/item?id=50692564) |
| 8 | ["This message has been on the screen for almost two hours now."](https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/) <sub>unsung.aresluna.org</sub> | 207 | [132](https://news.ycombinator.com/item?id=50680841) |
| 9 | [Four federal cases trace $974M in Nvidia chips and servers to China](https://ailately.com/articles/chip-smuggling-route-to-china) <sub>ailately.com</sub> | 195 | [84](https://news.ycombinator.com/item?id=50690625) |
| 10 | [Borland's DOS compilers, rebuilt from their own binaries](https://github.com/abedegno/borland-reborn) <sub>github.com</sub> | 191 | [75](https://news.ycombinator.com/item?id=50687448) |
<!-- digest:end -->
