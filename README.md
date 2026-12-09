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
### Latest: [2026-12-09](archive/2026/12/2026-12-09.md)

Top 10 of 54 stories so far, last updated 2026-12-09 21:07 UTC. **41** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [On Donald Knuth’s lecture “Claude and The Art of Computer Programming”](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) <sub>lesswrong.com</sub> | 1062 | [664](https://news.ycombinator.com/item?id=50809071) |
| 2 | [Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) <sub>blog.google</sub> | 950 | [473](https://news.ycombinator.com/item?id=50810966) |
| 3 | [Security Update Regarding HashiCorp CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) <sub>discuss.hashicorp.com</sub> | 771 | [331](https://news.ycombinator.com/item?id=50807594) |
| 4 | [Ask HN: I'm burned out](https://news.ycombinator.com/item?id=50808749) <sub>news.ycombinator.com</sub> | 767 | [420](https://news.ycombinator.com/item?id=50808749) |
| 5 | [The EU is sneaking Chat Control through the backdoor](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) <sub>thomasfazi.com</sub> | 743 | [290](https://news.ycombinator.com/item?id=50810882) |
| 6 | [Anneal – Formal verification for Rust programs in Lean 4](https://github.com/google/anneal) <sub>github.com</sub> | 714 | [205](https://news.ycombinator.com/item?id=50818064) |
| 7 | [State of AI, 2026](https://openrouter.ai/state-of-ai/2026) <sub>openrouter.ai</sub> | 599 | [193](https://news.ycombinator.com/item?id=50810899) |
| 8 | [Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html) <sub>web.eecs.umich.edu</sub> | 481 | [190](https://news.ycombinator.com/item?id=50813672) |
| 9 | [I am curious about the anti-AI motivations](https://twitter.com/ID_AA_Carmack/status/2130364067005251907) <sub>twitter.com</sub> | 479 | [1199](https://news.ycombinator.com/item?id=50812260) |
| 10 | [Kodak Revives Microfilm for Long-Term Records Preservation](https://www.kodak.com/en/company/press-release/kodak-revives-microfilm-for-long-term-records-preservation/) <sub>kodak.com</sub> | 452 | [226](https://news.ycombinator.com/item?id=50818663) |
<!-- digest:end -->
