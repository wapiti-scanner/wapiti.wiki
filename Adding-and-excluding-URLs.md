## Adding and Excluding URLs

These options add URLs to the crawl, or keep URLs and parameters out of the scan.

---

#### `-s` / `--start`: Add Starting URLs

If Wapiti does not find enough URLs from the base URL, use `-s` to give it more starting points. These URLs are treated like the base URL (depth 0). The option can be used several times.

The value is either a URL (starting with `http://` or `https://`) or the path of a text file with one URL per line. The file must be UTF-8 encoded; lines that do not start with `http://` or `https://` are ignored.

```
wapiti -u http://example.com/ -s http://example.com/login -s urls.txt
```

- The crawl also starts from `http://example.com/login`.
- The URLs listed in `urls.txt` are added as well.

Starting URLs are crawled even if they are outside the scope set with `--scope`.

---

#### `-x` / `--exclude`: Exclude URLs

`-x` keeps a URL out of the crawl and the attacks. A common use is excluding the logout URL, so that the scan does not destroy the session given with `--cookie` or obtained with a login form.

The option can be used several times. The value must start with `http://` or `https://`, and `*` matches any sequence of characters.

```
wapiti -u http://example.com/ -x http://example.com/logout
```

To exclude several URLs:

```
wapiti -u http://example.com/ -x http://example.com/logout -x "http://example.com/logout?*" -x "http://example.com/*/admin/*"
```

This excludes the logout URL, the logout URL with any query string, and any URL with an `/admin/` directory below the root.

> **Note**: a pattern such as `*/admin/*`, without the protocol scheme, is rejected. Write `http://example.com/*/admin/*` (or `https://...`) instead. Quote patterns that contain `*` or `?` so that your shell does not expand them.

When Wapiti logs in through a login form, it automatically excludes the logout links it finds on the page it lands on.

---

#### `-r` / `--remove`: Remove a Parameter from URLs

`-r` removes the given parameter from the URLs that Wapiti finds, before they are stored. Use it for parameters that only make URLs different without changing the page, such as session IDs or tracking parameters. The option can be used several times.

```
wapiti -u http://example.com/ -r sessionid -r utm_source
```

---

#### `--skip`: Do Not Attack a Parameter

`--skip` keeps the URLs and forms, but the attack modules do not inject payloads into the given parameter. Use it for parameters that must keep their value, such as an anti-CSRF token. The option can be used several times.

```
wapiti -u http://example.com/ --skip csrf_token
```
