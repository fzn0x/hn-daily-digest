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
### Latest: [2026-12-05](archive/2026/12/2026-12-05.md)

Top 10 of 68 stories so far, last updated 2026-12-05 20:34 UTC. **37** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) <sub>an.dywa.ng</sub> | 917 | [627](https://news.ycombinator.com/item?id=50762585) |
| 2 | [Your Attention Costs $100k](https://tornikeo.com/your-attention-costs-100k/) <sub>tornikeo.com</sub> | 915 | [410](https://news.ycombinator.com/item?id=50772169) |
| 3 | [Google Play Integrity locks out alternative operating systems](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems) <sub>consumerrights.wiki</sub> | 701 | [339](https://news.ycombinator.com/item?id=50770970) |
| 4 | [My OpenAI Dot made a discovery without me asking](https://echo.ls/dots-cwc/) <sub>echo.ls</sub> | 641 | [309](https://news.ycombinator.com/item?id=50768834) |
| 5 | [Intellectual Debt After Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) <sub>noemamag.com</sub> | 596 | [405](https://news.ycombinator.com/item?id=50757517) |
| 6 | [California to require businesses to provide customers with human support](https://calmatters.digitaldemocracy.org/bills/b-29278) <sub>calmatters.digitaldemocracy.org</sub> | 570 | [344](https://news.ycombinator.com/item?id=50771319) |
| 7 | [CleanYourTV: Remove Ads and Bloat from Android TV and Google TV](https://cleanyour.tv) <sub>cleanyour.tv</sub> | 538 | [181](https://news.ycombinator.com/item?id=50762368) |
| 8 | [Into which trinitarian heresy hath ye fallen?](https://blesswrong.com) <sub>blesswrong.com</sub> | 504 | [360](https://news.ycombinator.com/item?id=50764235) |
| 9 | [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography) <sub>anthropic.com</sub> | 500 | [419](https://news.ycombinator.com/item?id=50775641) |
| 10 | [I just heard from a reliable source that ECC P-256 was broken](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) <sub>schneier.com</sub> | 458 | [195](https://news.ycombinator.com/item?id=50767100) |
<!-- digest:end -->
