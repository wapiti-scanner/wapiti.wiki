## Controlling the Output

These options change what Wapiti prints in the terminal during a scan. To configure the report written at the end, see [Configuring reports](Configuring-reports).

---

#### `-v` / `--verbose`: Verbosity Level

- `0` (default): progress messages and findings.
- `1`: also prints each URL or form when an attack module starts attacking it.
- `2`: also prints every request sent by the attack modules, with its payload.

```
wapiti -u http://example.com/ -v 2
```

---

#### `--color`: Colored Output

Colors the messages by kind, which makes findings easier to spot:

- **red**: vulnerabilities and errors;
- **orange**: anomalies and warnings;
- **yellow**: start of each attack module;
- **blue** and **green**: progress information.

```
wapiti -u http://example.com/ --color
```

Colors are only used in the terminal, never in the log file.

---

#### `--log`: Log File

Also writes the output to a file. The file contains debug messages that are not printed in the terminal, which helps when reporting a bug.

```
wapiti -u http://example.com/ --log /path/to/wapiti.log
```
