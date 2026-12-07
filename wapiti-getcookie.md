## wapiti-getcookie

`wapiti-getcookie` is installed with Wapiti. It logs in to a website and saves the session cookies to a JSON file. Give that file to Wapiti with `-c` to run one or several scans with the same session (see [Cookie management](Cookie-management)).

### Interactive Mode

Give the login page with `-u` and the cookie file with `-c`:

```
wapiti-getcookie -u https://example.com/login -c cookies.json
```

1. `wapiti-getcookie` loads the page and keeps the cookies it sets.
2. It lists the forms found on the page. Type the number of the login form, or `q` to only keep the cookies set by the page.
3. It asks a value for each field. Press Enter to keep the value shown in brackets (hidden fields, anti-CSRF tokens, default values).
4. It submits the form, follows the redirections and saves the cookies to `cookies.json`.

If the file already exists, the cookies of other websites are kept and the cookies of this host are replaced.

Then run the scan with the saved session:

```
wapiti -u https://example.com/ -c cookies.json -x https://example.com/logout
```

### Non-interactive Mode

To log in without prompts, give the login data with `--form-data`. It is sent with the POST method to the URL given with `-u`:

```
wapiti-getcookie -u https://example.com/login -c cookies.json --form-data "user=admin&password=letmein"
```

Use `--form-enctype application/json` to send JSON data.

### Options

| Option | Description |
|---|---|
| `-u`, `--url` URL | Page to fetch first (required). It is also the login page. |
| `-c`, `--cookie` FILE | JSON file where the cookies are saved (required). |
| `--form-data` DATA | Login data to POST, instead of the interactive mode. |
| `--form-enctype` ENCTYPE | Content type of `--form-data` (default `application/x-www-form-urlencoded`). |
| `--auth-user`, `--auth-password`, `--auth-method` | HTTP authentication, as in Wapiti (see [HTTP and web form authentication](HTTP-and-Web-Form-authentication)). |
| `-p`, `--proxy` PROXY_URL | Proxy to use (see [Proxy usage](Proxy-Usage)). |
| `--tor` | Use the Tor network (`socks5://127.0.0.1:9050/`). |
| `--headless` MODE | Load the login page in the headless browser: `no` (default), `hidden` or `visible`. Useful when the login form is built by JavaScript. |
| `-A`, `--user-agent` AGENT | User-Agent to send. |
| `-H`, `--header` HEADER | Header to send with every request. Can be used several times. |

### In the Next Version

The development version (on the `master` branch, not yet released after 3.3.5) gives `wapiti-getcookie` the same login options as Wapiti:

- `--form-user`, `--form-password` and `--form-url` fill the login form without prompts;
- `--form-script` and `--side-file` run a login script or a Selenium IDE scenario;
- `--form-data` is sent to `--form-url` when it is given, and to `-u` otherwise;
- `-t`/`--timeout` and `--verify-ssl` are available;
- errors are reported instead of crashing, and the values of the cookies are no longer printed.
