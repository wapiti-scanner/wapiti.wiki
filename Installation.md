## Installation

Wapiti requires **Python 3.12, 3.13, 3.14 or 3.15**. It is a command-line tool, tested on Linux and macOS.

### With pip (recommended)

Use a virtual environment to avoid conflicts with the Python packages of your system:

```bash
python3 -m venv wapiti3_env
. wapiti3_env/bin/activate
pip install wapiti3
```

This installs three commands:

| Command | Purpose |
|---|---|
| `wapiti` | The scanner |
| `wapiti-getcookie` | Logs in to a website and saves the session cookies to a file (see [wapiti-getcookie](wapiti-getcookie)) |
| `wapiti-install-headless-browser` | Downloads the Firefox build used by the headless crawler |

### From the source code

```bash
git clone https://github.com/wapiti-scanner/wapiti.git
cd wapiti
pip install .
```

### Optional components

- **Headless browser**: the `--headless` crawler, the `--side-file` and `--browser-login` authentications and the headless login modes use Firefox through [Playwright](https://playwright.dev/python/). Playwright is installed with Wapiti, but its Firefox is not. Download it once with:
  ```bash
  wapiti-install-headless-browser
  ```
  If the browser is missing, Wapiti prints a warning and falls back to the standard crawler. A system-wide Firefox or geckodriver is not used.

- **sslscan**: the `ssl` module runs the [sslscan](https://github.com/rbsec/sslscan) program. Install it with your package manager and make sure it is in your `PATH`.

- **Databases of some modules**: the `wapp`, `nikto` and `htp` modules use databases downloaded from the Internet. Refresh them with `wapiti --update` (see [Miscellaneous options](Miscellaneous-Options)).

### Docker

The repository provides Dockerfiles. They are not published as images, so build them yourself:

```bash
docker build -t wapiti .                               # standard image
docker build -t wapiti-headless -f Dockerfile.headless .   # image with Playwright's Firefox
docker run --rm -it wapiti -u http://example.com/
```

Wapiti stores its sessions and reports in `~/.wapiti/` inside the container. Mount a volume on that directory, or use `-o` with a mounted path, to keep the report.

`Dockerfile.endpoint` builds the PHP endpoint used by the SSRF and XXE modules (see [Custom HTTP and DNS endpoints](Custom-HTTP-and-DNS-Endpoints-for-Attacks)).
