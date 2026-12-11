## Session Management

Wapiti stores the crawled URLs and forms, the findings and the progress of the attacks in a session file (an SQLite database). When you scan the same target again, it resumes from where it stopped instead of starting over:

- if the crawl was interrupted, it resumes the crawl;
- if the attacks had started, it skips the crawl and goes on with the attacks;
- URLs already attacked by a module are not attacked again by that module.

A session is identified by the base URL and the scope: `-u http://example.com/ --scope folder` and `-u http://example.com/ --scope domain` use different sessions.

Session files are kept in `~/.wapiti/scans/`, named `<host>_<scope>_<hash>.db`, next to a `.json` file holding the state of the crawler. If Wapiti says that a session file was created by an older version and cannot be loaded, run the scan again with `--flush-session` (or delete the file). Since Wapiti 3.3.6, sessions created by older versions are migrated instead.

### Available Options

- **`--skip-crawl`**

  Does not crawl at all: the attacks run on the URLs found during a previous scan, even if that crawl was not finished.

- **`--resume-crawl`**

  If the attacks had started, Wapiti does not crawl again by default. This option resumes the crawl anyway, keeping the findings and the progress of the attacks.

- **`--flush-attacks`**

  Deletes the findings and the progress of the attacks, but keeps the crawled URLs. Use it to run the attacks again from scratch, for example after updating Wapiti or changing modules.

  ```
  wapiti -u http://example.com/ --flush-attacks
  ```

- **`--flush-session`**

  Deletes everything stored for this target and scope (crawl and attacks). The next scan starts from scratch.

  ```
  wapiti -u http://example.com/ --flush-session
  ```

- **`--store-session` <PATH>**

  Directory where the session files are stored, instead of `~/.wapiti/scans/`.

- **`--store-config` <PATH>**

  Directory where Wapiti stores its configuration data, instead of `~/.wapiti/config/`: the databases of the `wapp`, `nikto` and `htp` modules, the CVE data and the certificate authority of the intercepting proxy (see [Advanced crawling](Advanced-Crawling)).

### Common Use Cases

- **Run a fresh scan** of a target you already scanned: add `--flush-session`.
- **Try other modules** on an already crawled website: `wapiti -u http://example.com/ --skip-crawl -m xxe,timesql`. Modules that already ran keep their progress.
- **Scan in several steps**: crawl only with `-m ""` (see [Choosing attack modules](Choosing-attack-modules)), then run the attacks later with `--skip-crawl`.
