## Basic Usage of Wapiti

This page covers the options you need for a first scan: `-u`, `--scope` and `-v`.

A scan runs in two phases:

1. **Crawling**: Wapiti explores the target from the base URL and stores every URL and form it finds. Passive modules analyse the responses during this phase.
2. **Attacking**: each active attack module sends its payloads to the URLs and forms that were found.

A report is written at the end (see [Configuring reports](Configuring-reports)).

### 1. Starting a Scan

The `-u` (or `--url`) option sets the base URL. It is the starting point of the crawl and defines the scope of the scan.

```bash
wapiti -u http://example.com/
```

The URL must include the protocol scheme (`http://` or `https://`). When the URL has no path, Wapiti adds a trailing `/`.

### 2. Defining the Scope

The `--scope` option sets how far Wapiti explores from the base URL. The default scope is `folder`.

```bash
wapiti -u http://example.com/ --scope folder
```

Let's say a target has three websites on different subdomains linked together. Existing URLs are the following:

- http://example.com/
- http://example.com/index.html
- http://example.com/archive/index.html
- http://example.com/archive/search.php
- http://blog.example.com/
- http://blog.example.com/?id=1
- http://blog.example.com/search?term=wapiti
- http://blog.example.com/search?term=infosec
- http://dev.example.com/admin/

Here is what Wapiti scans with each scope:

- **url**: only the exact URL you provide. With `wapiti -u "http://blog.example.com/?id=1" --scope url`, Wapiti only scans `http://blog.example.com/?id=1` with this query string. A form found on that page is also in scope if it sends its data to the same exact URL.

- **page**: the page you provide, whatever the query string. With `-u http://blog.example.com/search --scope page`, both `http://blog.example.com/search?term=wapiti` and `http://blog.example.com/search?term=infosec` are scanned.

- **folder** (default): every URL in the directory of the base URL and its subdirectories. With `wapiti -u http://example.com/archive/ --scope folder`, Wapiti scans `index.html` and `search.php` in `http://example.com/archive/`.

- **subdomain**: every URL on the host of the base URL. With `-u "http://blog.example.com/?id=1" --scope subdomain`, Wapiti scans every URL on `blog.example.com`.

- **domain**: every URL on the registered domain of the base URL and all its subdomains. `wapiti -u http://blog.example.com/ --scope domain` scans `example.com`, `blog.example.com` and `dev.example.com`.

- **punk**: no limit. Wapiti follows links to any website, including websites you are not allowed to test. Use with caution.

### 3. Controlling Verbosity

The `-v` (or `--verbose`) option sets how much Wapiti prints during the scan.

- **0** (default): progress messages and findings.
- **1**: also prints each URL or form when an attack module starts attacking it.
- **2**: also prints every request sent by the attack modules. Useful to debug or to see exactly what Wapiti sends.

```bash
wapiti -u http://example.com/ -v 2
```

See [Controlling the output](Controlling-the-output) for colors and log files.

### 4. Practical Example

To scan the whole `shop.example.com` host, print each attacked URL and get a JSON report:

```bash
wapiti -u http://shop.example.com/ --scope subdomain -v 1 -f json -o shop.json
```

- `-u http://shop.example.com/`: sets the base URL.
- `--scope subdomain`: scans every page of the `shop.example.com` host.
- `-v 1`: prints each attacked URL and form.
- `-f json -o shop.json`: writes the report in JSON to `shop.json`.

### 5. Interrupting a Scan

You can press **Ctrl+C** at any time:

- **During the crawl**, Wapiti waits for the running requests, saves what it found and moves on to the attacks. The next scan of the same target resumes the crawl (see [Session management](Session-management)).
- **During the attacks**, Wapiti asks what to do:
  - `r`: stop here and generate the **report**;
  - `n`: move to the **next** attack module;
  - `q`: **quit** without generating the report;
  - `c`: **continue** the current attack.

The URLs already attacked are saved, so a later scan of the same target does not attack them again with the same module.

### Going Further

The other pages of this wiki (see the sidebar) cover authentication, module selection, crawler limits and reports.
