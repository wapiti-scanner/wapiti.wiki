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

`wapiti-getcookie` accepts the login options of Wapiti (see [Authentication](HTTP-and-Web-Form-authentication)), which log in without prompts:

```
wapiti-getcookie -u https://example.com/ -c cookies.json --form-user admin --form-password letmein --form-url https://example.com/login
wapiti-getcookie -u https://example.com/login -c cookies.json --form-data "user=admin&password=letmein"
wapiti-getcookie -u https://example.com/ -c cookies.json --form-script login.py
wapiti-getcookie -u https://example.com/ -c cookies.json --side-file login.side
```

- `--form-user` and `--form-password` fill the login form found on `--form-url` (by default the page given with `-u`).
- `--form-data` is sent with the POST method to `--form-url`, or to `-u` when `--form-url` is not given. Use `--form-enctype application/json` to send JSON data.
- `--form-script` runs a login script and `--side-file` replays a Selenium IDE scenario.

The values of the cookies are not printed, only their names.

### Browser Login

For a login that can't be automated (SSO, captcha, two-factor authentication...), `--browser-login` opens a Firefox window on the given URL, or on `-u` when no URL is given. Log in by hand, then close the window or press Enter in the terminal: the cookies of the browser are saved to the file.

```
wapiti-getcookie -u https://example.com/ -c cookies.json --browser-login
```

The window needs a graphical display: to scan from a server, run this command on your workstation and copy `cookies.json` to the server.

### Options

| Option | Description |
|---|---|
| `-u`, `--url` URL | Page to fetch first (required). It is also the login page when `--form-url` is not given. |
| `-c`, `--cookie` FILE | JSON file where the cookies are saved (required). |
| `--form-user`, `--form-password` | Credentials to type in the login form. |
| `--form-url` URL | Page holding the login form, or receiving `--form-data`. |
| `--form-data` DATA | Login data to POST, instead of the interactive mode. |
| `--form-enctype` ENCTYPE | Content type of `--form-data` (default `application/x-www-form-urlencoded`). |
| `--form-script` FILE | Python login script (see [Authentication](HTTP-and-Web-Form-authentication#custom-python-script)). |
| `-sf`, `--side-file` FILE | Selenium IDE scenario to replay. |
| `--browser-login` [URL] | Open a browser window to log in by hand. |
| `--auth-user`, `--auth-password`, `--auth-method` | HTTP authentication, as in Wapiti (see [HTTP and web form authentication](HTTP-and-Web-Form-authentication)). |
| `-p`, `--proxy` PROXY_URL | Proxy to use (see [Proxy usage](Proxy-Usage)). |
| `--tor` | Use the Tor network (`socks5://127.0.0.1:9050/`). |
| `--headless` MODE | Load the login page in the headless browser: `no` (default), `hidden` or `visible`. Useful when the login form is built by JavaScript. |
| `-t`, `--timeout` SECONDS | Timeout of the requests. |
| `--verify-ssl` {0,1} | Check the SSL certificates (default: no check). |
| `-A`, `--user-agent` AGENT | User-Agent to send. |
| `-H`, `--header` HEADER | Header to send with every request. Can be used several times. |

When several login options are given, the side file runs first, then the browser login, then one of `--form-script`, `--form-data` or `--form-user`/`--form-password`, in that order.
