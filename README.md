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
### Latest: [2026-12-14](archive/2026/12/2026-12-14.md)

Top 10 of 30 stories so far, last updated 2026-12-14 14:04 UTC. **46** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release](https://gravitylinux.org/blog/m4-release/) <sub>gravitylinux.org</sub> | 622 | [298](https://news.ycombinator.com/item?id=50880229) |
| 2 | [GitHub Sponsors is still not paying thousands of dollars to open source devs](https://tadhglewis.dev/github-sponsors-not-paid/) <sub>tadhglewis.dev</sub> | 597 | [81](https://news.ycombinator.com/item?id=50888574) |
| 3 | [First steps on a new server](https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/) <sub>david.alvarezrosa.com</sub> | 580 | [276](https://news.ycombinator.com/item?id=50876802) |
| 4 | [I’m leaving Canonical and planning to support open source software in Namibia](https://vurt.org/articles/leaving-canonical/) <sub>vurt.org</sub> | 539 | [142](https://news.ycombinator.com/item?id=50882876) |
| 5 | [DeepSeek-v4.1-Flash-1214](https://api-docs.deepseek.com/zh-cn/updates/) <sub>api-docs.deepseek.com</sub> | 424 | [196](https://news.ycombinator.com/item?id=50889013) |
| 6 | [Ask HN: Best podcasts of 2026?](https://news.ycombinator.com/item?id=50876124) <sub>news.ycombinator.com</sub> | 415 | [466](https://news.ycombinator.com/item?id=50876124) |
| 7 | [The SØPHIA Android app can spot undercover cop cars using WiFi and Bluetooth](https://www.thedrive.com/news/your-phone-can-spot-undercover-cop-cars-for-you-using-wifi-and-bluetooth) <sub>thedrive.com</sub> | 409 | [180](https://news.ycombinator.com/item?id=50839932) |
| 8 | [I turned my hometown into a 144 km² open world by talking to an old Echo Dot](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/) <sub>quesma.com</sub> | 396 | [156](https://news.ycombinator.com/item?id=50876644) |
| 9 | [Ask HN: What are you working on? (December 2026)](https://news.ycombinator.com/item?id=50880426) <sub>news.ycombinator.com</sub> | 333 | [1091](https://news.ycombinator.com/item?id=50880426) |
| 10 | [Google Fi adds Verizon as a second 5G network](https://blog.google/products-and-platforms/products/google-fi-wireless/super-network/) <sub>blog.google</sub> | 259 | [182](https://news.ycombinator.com/item?id=50879762) |
<!-- digest:end -->
