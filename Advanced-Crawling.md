# Advanced Crawling with Wapiti

Here are a few ways to control the crawler more precisely.

## Attack a Specific URL or Form

As shown in [Basic usage](Basic-usage), the `--scope` option restricts the crawler to a part of a website.

To attack a single URL, use the `url` scope:

```bash
wapiti -u "http://target.tld/my/potential/vulnerable/script.php?id=3" --scope url
```

If the resource is a form receiving data through POST, give the data with `--data`:

```bash
wapiti -u "http://target.tld/my/potential/vulnerable/form.php" --scope page --data "user=1&password=1"
```

> **Note**: `--data` only applies to the base URL (given with `-u`), which is then requested with the POST method. The data must be URL-encoded (`name=value&name2=value2`). To attack JSON or XML APIs, see [Attacking APIs](Attacking-APIs).

## Crawling JavaScript-based Websites

Websites built with JavaScript frameworks (Angular, React, Vue, jQuery...) create links and send requests from scripts. The standard crawler parses HTML and cannot see them.

Wapiti offers a semi-automated and a fully automated way to crawl such websites. Both rely on an intercepting proxy built into Wapiti: every request that goes through it is recorded, including XHR/fetch requests, then attacked.

### Semi-automated: Browse Through the Intercepting Proxy

With `--mitm-port`, Wapiti does not crawl by itself. It starts the intercepting proxy on the given port and records what you browse:

```bash
wapiti -u "http://target.tld/" --mitm-port 8080
```

1. Configure your browser to use the HTTP proxy `127.0.0.1:8080`.
2. Browse the target website. Only the requests to hosts in the scope are recorded.
3. Press **Ctrl+C** in the terminal when you are done. Wapiti then attacks what was recorded.

To browse HTTPS websites, your browser must trust the certificate authority of the proxy. Wapiti creates it the first time and stores it in `~/.wapiti/config/ca/wapiti-ca.pem` (or in the `ca` folder of the directory given with `--store-config`). Its path is printed when the proxy starts, and you can also download it from `http://127.0.0.1:8080/` once your browser uses the proxy. Import it as a trusted authority, preferably in a dedicated browser profile.

> Wapiti versions before 3.3.4 used mitmproxy and its certificate authority. That certificate is no longer used: import `wapiti-ca.pem` instead.

The intercepting proxy also handles multipart forms with files, raw bodies (XML, text...), WebSocket connections and server-sent events. It can forward its traffic through the proxy given with `-p` (HTTP, HTTPS or SOCKS, see [Proxy usage](Proxy-Usage)).

### Fully Automated: Headless Crawler

With `--headless`, Wapiti drives a Firefox browser through the intercepting proxy. The browser loads each page, runs its scripts, clicks on JavaScript links and buttons, opens modals and fills forms.

The headless crawler needs the Firefox build of Playwright. Install it once with:

```bash
wapiti-install-headless-browser
```

Values of `--headless`:

- `no` (default): the standard crawler is used.
- `hidden`: the headless crawler is used, without showing the browser window.
- `visible`: the headless crawler is used, and you can watch the browser.
- `both`: the standard crawler runs first, then the headless crawler (hidden) explores the same starting URLs. This combines the speed of the standard crawler with the coverage of the headless one.

```bash
wapiti -u "http://target.tld/" --headless hidden
```

### Tuning the Headless Crawler

The proxy used by the headless browser listens on port 8080 by default. If that port is already in use, pick another one with `--mitm-port`:

```bash
wapiti -u "http://target.tld/" --headless hidden --mitm-port 8888
```

The headless crawler is slower than the standard one. After loading a page, Wapiti waits before analysing it so that scripts and XHR requests have time to run. The default wait is 2 seconds; change it with `--wait`:

```bash
wapiti -u "http://target.tld/" --headless hidden --wait 5
```

> **Tip**: increase the wait on complex pages sending many XHR requests. A longer wait slows down the whole crawl.

The crawler limits (`--depth`, `--max-links-per-page`, `--max-files-per-dir`, `--max-scan-time`, see [Crawler limits](Crawler-Limitations-and-Request-Throttling)) also apply to the headless crawler.

The headless browser is also used by some authentication methods (login forms, `--side-file`, `--form-script`) when `--headless` is set: see [HTTP and web form authentication](HTTP-and-Web-Form-authentication).
