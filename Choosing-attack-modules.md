## Choosing Attack Modules

Wapiti has two kinds of modules:

- **Active modules** send payloads to the URLs and forms found during the crawl, after the crawl.
- **Passive modules** send no request of their own. They analyse the responses received during the crawl (headers, cookies, content). Two of them, `information_disclosure` and `stacktrace_disclosure`, also analyse the responses received by the active modules.

Both kinds are selected with the same `-m` option.

---

### `-m` / `--module`: Select Modules

Give module names separated by commas:

```
wapiti -u http://example.com/ -m sql,xss,exec
```

- **Default**: without `-m`, Wapiti uses the `common` modules (marked *used by default* below).
- **Presets**: `common`, `passive` (all passive modules) and `all` (every module, slow and seldom useful).
- **Adding modules**: combine a preset with other modules, for example `-m common,xxe`.
- **Removing modules**: prefix a name with `-`. Example: `-m common,-ssl` (common modules except `ssl`) or `-m all,-buster,-nikto`. Removal only applies to modules selected earlier in the list.
- **Limiting to an HTTP method**: add `:get` or `:post` after a module name. `-m "xss:get,exec:post"` runs the XSS module on URLs (GET) only and the exec module on forms (POST) only. `-m "common,-sql:post"` keeps the SQL module on URLs only.
- **Crawl only**: give an empty value, `-m ""`. No module runs, not even the passive ones. Wapiti crawls the website and writes a report listing no vulnerability, which is useful with `-dr 1` to get the list of crawled URLs (see [Configuring reports](Configuring-reports)).
- **Passive scan**: `-m passive` crawls the website and only runs the passive modules, without sending any payload.

---

### `--list-modules`: List Modules

```
wapiti --list-modules
```

Prints the active modules with a short description, marks the default ones, and exits.

---

### `-l` / `--level`: Attack Level

- **1** (default): payloads are injected into the value of each parameter.
- **2**: some modules (`xss`, `permanentxss`, `sql`, `ssrf`, `xxe`) also inject their payloads as the whole query string, which finds scripts reading the raw query string. This sends more requests.

```
wapiti -u http://example.com/ -l 2
```

---

### Available Modules

#### Active modules

| Module | Default | Description |
|---|---|---|
| `backup` | | Looks for backup copies of the scripts found (`index.php.bak`, `index.php~`...). |
| `brute_login_form` | | Tries known weak credentials (like admin/admin) on login forms. |
| `buster` | | Brute-forces paths to find hidden files and directories. |
| `cms` | | Detects the CMS (Drupal, Joomla, Magento, PrestaShop, SPIP, TYPO3, WordPress), its version and its plugins. See `--cms` below. |
| `crlf` | | CRLF injection (HTTP response splitting). |
| `csrf` | | Forms without anti-CSRF protection. |
| `exec` | yes | Command and code execution. |
| `file` | yes | Path traversal, file inclusion and file disclosure. |
| `htaccess` | | Access controls that can be bypassed with another HTTP method. |
| `htp` | | Identifies web technologies and versions with the HashThePlanet database (updated with `--update`). |
| `ldap` | | LDAP injection. |
| `log4shell` | | Log4Shell (CVE-2021-44228). Uses the DNS endpoint (see [Custom HTTP and DNS endpoints](Custom-HTTP-and-DNS-Endpoints-for-Attacks)). |
| `methods` | | Uncommon HTTP methods (such as PUT) allowed by a script. |
| `network_device` | | Detects network devices and their version (Fortinet, Ivanti, Palo Alto, Citrix...). |
| `nikto` | | Looks for known dangerous scripts with the Nikto database (updated with `--update`). |
| `permanentxss` | yes | Stored (permanent) cross-site scripting. |
| `printer` | | Detects HP and EPSON printers. |
| `redirect` | yes | Open redirects. |
| `shellshock` | | Shellshock (CVE-2014-6271). |
| `spring4shell` | | Spring4Shell (CVE-2022-22965). |
| `sql` | yes | SQL and XPath injection, error-based and boolean-based (blind). |
| `ssl` | yes | TLS configuration and certificate. Requires the `sslscan` program (see [Installation](Installation)). |
| `ssrf` | yes | Server-side request forgery. Uses the HTTP endpoints (see [Custom HTTP and DNS endpoints](Custom-HTTP-and-DNS-Endpoints-for-Attacks)). |
| `takeover` | | Subdomains vulnerable to takeover (CNAME records pointing to an unclaimed service or domain). |
| `timesql` | | Blind SQL injection, time-based. Slow. |
| `upload` | yes | Unrestricted file upload. |
| `wapp` | | Identifies web technologies and their versions with a Wappalyzer database, and reports known CVEs for the versions of some common software (Apache, nginx, PHP, WordPress, jQuery...). Databases updated with `--update`. |
| `wp_enum` | | *Deprecated*: WordPress plugins and themes. Use `cms` instead. |
| `xss` | yes | Reflected cross-site scripting. |
| `xxe` | | XML external entity injection. Uses the HTTP endpoints. |

#### Passive modules

| Module | Default | Description |
|---|---|---|
| `cookieflags` | yes | Cookies without the `HttpOnly` or `Secure` flag. |
| `csp` | yes | Missing or weak Content Security Policy. |
| `http_headers` | yes | Missing or misconfigured security headers (HSTS, X-Frame-Options, X-Content-Type-Options...). |
| `https_redirect` | yes | HTTP pages not redirected to HTTPS. |
| `inconsistent_redirection` | yes | Redirections whose body still holds the content of the page. |
| `information_disclosure` | yes | Server paths leaked in responses. |
| `stacktrace_disclosure` | yes | Stack traces and error messages leaked in responses (Python, PHP, Java, .NET, Node.js, Ruby, Go). |
| `unsecure_password` | yes | Passwords sent over an unencrypted connection. |

`--list-modules` does not show the passive modules yet, but they are selected with `-m` like the others.

To avoid flooding the report, passive modules report the same kind of issue a limited number of times. Wapiti prints how many similar alerts were left out at the end of the crawl, and the reports give that number for each category.

---

### Module-Specific Options

#### `--cms`: CMS to check (module `cms`)

Limits the `cms` module to the given CMS, separated by commas: `drupal`, `joomla`, `magento`, `prestashop`, `spip`, `typo3`, `wp` (WordPress). Without `--cms`, the module checks all of them.

```bash
wapiti -u "http://target.com/" -m cms --cms wp,joomla
```

The `cms` module must be selected with `-m`, otherwise Wapiti refuses the option.

#### `--wapp-url` and `--wapp-dir`: Wappalyzer database (module `wapp`)

The `wapp` module identifies technologies with a [Wappalyzer](https://github.com/wapiti-scanner/wappalyzerfork) database. These options require `-m wapp` or `--update`.

- **`--wapp-url WAPP_URL`**: downloads the database from this URL instead of the default one (`https://raw.githubusercontent.com/wapiti-scanner/wappalyzerfork/main/`). The URL must serve the same files as that repository (`src/categories.json`, `src/groups.json`, `src/technologies/`). For a private GitLab repository, set the `GITLAB_PRIVATE_TOKEN` environment variable.
- **`--wapp-dir WAPP_DIR`**: takes the database from a local directory instead of downloading it, for example on a computer without Internet access. The directory must hold `categories.json`, `groups.json` and a `technologies/` folder. The files are copied into the configuration directory of Wapiti.

```bash
wapiti --update -m wapp --wapp-url "https://example.com/my-wappalyzer-fork/"
wapiti --update -m wapp --wapp-dir /path/to/wappalyzer_db
```

#### Endpoints (modules `ssrf`, `xxe`, `log4shell`)

See [Custom HTTP and DNS endpoints](Custom-HTTP-and-DNS-Endpoints-for-Attacks).
