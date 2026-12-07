## Crawler Limits and Request Throttling

These options limit how much of the website Wapiti explores and attacks, and how long the scan lasts. Use them on large websites, or when the scan must stay discreet.

To keep URLs or parameters out of the scan, see [Adding and excluding URLs](Adding-and-excluding-URLs) (`-x`, `-r`, `--skip`).

| Option | Default | Description |
|---|---|---|
| `-d DEPTH`, `--depth DEPTH` | `40` | Maximum number of links followed from a starting URL. The base URL and the URLs given with `-s` have depth 0. |
| `--max-links-per-page MAX` | `100` | Maximum number of in-scope links extracted from each page. |
| `--max-files-per-dir MAX` | `0` (no limit) | Maximum number of pages explored in each directory. |
| `--max-scan-time SECONDS` | no limit | Maximum duration of the crawl, in seconds (decimals accepted). Once reached, Wapiti stops crawling and starts the attacks. |
| `--max-attack-time SECONDS` | no limit | Maximum duration of **each** attack module, in seconds (decimals accepted). Once reached, Wapiti moves to the next module. |
| `--max-parameters MAX` | `0` (no limit) | URLs and forms with more than `MAX` parameters are removed before the attacks. |
| `-S FORCE`, `--scan-force FORCE` | `normal` | Limits how many URLs sharing the same pattern are kept (see below). |
| `--tasks TASKS` | `32` | Number of concurrent tasks used to crawl the target. Attack modules that run in parallel also use this number. Must be 1 or more. |

### `--scan-force`

Many websites expose the same script with many different parameter values (`article.php?id=1`, `article.php?id=2`, ...). Attacking all of them takes time and seldom finds anything new. `--scan-force` limits how many URLs with the same path and parameter names Wapiti keeps during the crawl.

From the most restrictive to the least restrictive: `paranoid`, `sneaky`, `polite`, `normal`, `aggressive`, `insane`. With `insane`, every URL is kept.

```bash
wapiti -u http://example.com/ -S polite --max-scan-time 600 --max-attack-time 300
```

This example keeps few variants of each URL pattern, crawls for 10 minutes at most, and gives each attack module 5 minutes at most.

### Slowing Down

Wapiti has no option to wait between requests. To reduce the load on the target, lower `--tasks`:

```bash
wapiti -u http://example.com/ --tasks 2
```
