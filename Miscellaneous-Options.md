## Miscellaneous Options

- **`--update`**
  Updates the databases used by some modules, then exits without scanning:
  - `wapp`: Wappalyzer database and CVE data;
  - `nikto`: Nikto database;
  - `htp`: HashThePlanet database (rebuilt from the latest release of the project).

  Without `-m`, every module that has a database is updated. Use `-m` to update only some of them. The databases are stored in `~/.wapiti/config/` (see `--store-config` in [Session management](Session-management)).

  ```bash
  wapiti --update
  wapiti --update -m wapp
  ```

  `--update` does not update Wapiti itself. To upgrade Wapiti, run `pip install --upgrade wapiti3`.

- **`--no-bugreport`**
  When an attack module crashes, Wapiti sends a bug report to the developers (to `https://wapiti3.ovh/`) to help fix it. The report holds the error, its traceback, the module name and the request being attacked, which includes the URL and parameters of the target. Use this option to disable these reports, for example on confidential targets.

  ```bash
  wapiti -u "http://target.com/" --no-bugreport
  ```

- **`--version`**
  Prints the version of Wapiti and exits.

- **`-h`, `--help`**
  Prints every option with a short description and exits. The [manual page](https://github.com/wapiti-scanner/wapiti/blob/master/doc/wapiti.ronn) in the repository describes them as well.

For the options of the `wapp` module (`--wapp-url`, `--wapp-dir`) and the `cms` module (`--cms`), see [Choosing attack modules](Choosing-attack-modules).
