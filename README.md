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
### Latest: [2026-12-15](archive/2026/12/2026-12-15.md)

Top 10 of 30 stories so far, last updated 2026-12-15 12:04 UTC. **47** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [DeepSeek-v4.1-Flash-1214](https://api-docs.deepseek.com/zh-cn/updates/) <sub>api-docs.deepseek.com</sub> | 2209 | [932](https://news.ycombinator.com/item?id=50889013) |
| 2 | [Skydive](https://openai.com/index/meet-skydive/) <sub>openai.com</sub> | 1470 | [1245](https://news.ycombinator.com/item?id=50895017) |
| 3 | [Permission received from Arm to keep running this site](https://arm.jonpalmisc.com/?date=20261214) <sub>arm.jonpalmisc.com</sub> | 837 | [96](https://news.ycombinator.com/item?id=50894458) |
| 4 | [GPT-6.3 Astra is a beast at video creation and 3D modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) <sub>simonwillison.net</sub> | 681 | [305](https://news.ycombinator.com/item?id=50899404) |
| 5 | [HashiCorp HCP Terraform is still down after the weekend](https://status.hashicorp.com) <sub>status.hashicorp.com</sub> | 654 | [401](https://news.ycombinator.com/item?id=50889233) |
| 6 | [Gemini Agent](https://gemini.google/overview/agent/) <sub>gemini.google</sub> | 555 | [267](https://news.ycombinator.com/item?id=50893169) |
| 7 | [No home](https://ethanmarcotte.com/wrote/no-home/) <sub>ethanmarcotte.com</sub> | 463 | [176](https://news.ycombinator.com/item?id=50894248) |
| 8 | [Technical Review at Oxide](https://rfd.shared.oxide.computer/rfd/0801) <sub>rfd.shared.oxide.computer</sub> | 398 | [123](https://news.ycombinator.com/item?id=50895419) |
| 9 | [I cut GTA Online loading times by 70% (2021)](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/) <sub>nee.lv</sub> | 364 | [156](https://news.ycombinator.com/item?id=50893962) |
| 10 | [MacBooks can feel what you type: read keystrokes from the built-in motion sensor](https://github.com/ds-kimi/keytremor) <sub>github.com</sub> | 357 | [107](https://news.ycombinator.com/item?id=50896804) |
<!-- digest:end -->
