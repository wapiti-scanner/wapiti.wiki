## Cookie Management

Session cookies are the simplest way to scan as a logged-in user: log in with your browser or with [wapiti-getcookie](wapiti-getcookie), then give the cookies to Wapiti.

> **Exclude the logout URL** with `-x` (see [Adding and excluding URLs](Adding-and-excluding-URLs)), otherwise the crawler may end the session during the scan.

### Available Options

- **`-c`, `--cookie` <COOKIE_FILE_OR_BROWSER_NAME>**

  Loads cookies from a JSON cookie file, such as the one written by [wapiti-getcookie](wapiti-getcookie). Only the cookies set for the host of the base URL or one of its parent domains are used.

  You can also load the cookies of your browser by giving its name, `firefox` or `chrome`. Log in to the target with that browser first.

  ```
  wapiti -u https://example.com/ -c cookies.json
  wapiti -u https://example.com/ -c firefox
  ```

- **`-C`, `--cookie-value` <COOKIE_VALUE>**

  Sends the given `Cookie` header with every request. Use the format of the HTTP header: `name=value` pairs separated by semicolons. This is the quickest way to reuse a session copied from the developer tools of your browser.

  ```
  wapiti -u https://example.com/ --cookie-value "PHPSESSID=5f4dcc3b5aa765d61d8327deb882cf99; cookie_2=somevalue"
  ```

- **`--drop-set-cookie`**

  Ignores the cookies set by the website in its responses (`Set-Cookie` headers). The cookies loaded with `-c` are kept. Use it when the website would otherwise replace your session cookie during the scan.

### Cookie File Format

You can write the file given to `-c` yourself. Cookies are grouped by domain, then by path:

```json
{
    ".example.com": {
        "/": {
            "PHPSESSID": {
                "value": "5f4dcc3b5aa765d61d8327deb882cf99",
                "version": 0,
                "secure": false,
                "expires": null,
                "port": null
            }
        }
    }
}
```

Every field shown above is required.
