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
### Latest: [2026-12-08](archive/2026/12/2026-12-08.md)

Top 10 of 57 stories so far, last updated 2026-12-08 18:27 UTC. **40** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Thank You HN: Six Years of Mathematics](https://news.ycombinator.com/item?id=50798828) <sub>news.ycombinator.com</sub> | 1232 | [153](https://news.ycombinator.com/item?id=50798828) |
| 2 | [Ten years ago I asked HN for help](https://news.ycombinator.com/item?id=50805617) <sub>news.ycombinator.com</sub> | 1206 | [193](https://news.ycombinator.com/item?id=50805617) |
| 3 | [Unprivileged users can hijack TCP ports on Linux kernels since 4.11](https://www.openwall.com/lists/oss-security/2026/12/07/3) <sub>openwall.com</sub> | 739 | [167](https://news.ycombinator.com/item?id=50800677) |
| 4 | [Security Update Regarding HashiCorp CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) <sub>discuss.hashicorp.com</sub> | 665 | [263](https://news.ycombinator.com/item?id=50807594) |
| 5 | [Alpöge claims proofs for ABC, Vojta, and other major number theory conjectures](https://twitter.com/__alpoge__/status/2130080183470411888) <sub>twitter.com</sub> | 632 | [607](https://news.ycombinator.com/item?id=50802204) |
| 6 | [Critical Vulnerability Chain in TeamViewer Clients](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) <sub>teamviewer.com</sub> | 533 | [146](https://news.ycombinator.com/item?id=50793983) |
| 7 | [No Internet, No Problem: LoRa for an Off-Grid Alpine Hut](https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) <sub>jakobmaier.at</sub> | 523 | [170](https://news.ycombinator.com/item?id=50793627) |
| 8 | [They are vibecoding in the field](https://fig.blue/posts/they-are-vibecoding-in-the-field/) <sub>fig.blue</sub> | 483 | [275](https://news.ycombinator.com/item?id=50797510) |
| 9 | [Ask HN: Is learning a waste of time?](https://news.ycombinator.com/item?id=50797973) <sub>news.ycombinator.com</sub> | 444 | [412](https://news.ycombinator.com/item?id=50797973) |
| 10 | [Allstate CEO: widespread tech outage was 'necessary' and done 'intentionally'](https://techcrunch.com/2026/12/07/allstate-ceo-says-widespread-tech-outage-was-necessary-and-done-intentionally/) <sub>techcrunch.com</sub> | 343 | [213](https://news.ycombinator.com/item?id=50803268) |
<!-- digest:end -->
