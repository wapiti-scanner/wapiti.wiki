## Configuring Reports

At the end of the attacks, Wapiti writes a report listing the vulnerabilities, the anomalies (such as server errors caused by a payload) and additional information (technologies detected, etc.). For each finding, the report gives the request to reproduce it, including as a `curl` command.

### Options

- **`-f`, `--format` <FORMAT>**

  Format of the report. The default is `html`. Available formats:

  | Format | Output |
  |---|---|
  | `html` | A folder with an HTML page and its CSS and JavaScript files. Open the page in a browser. |
  | `json` | A JSON file, to process the results with other tools. |
  | `xml` | An XML file. |
  | `txt` | A plain text file. |
  | `md` | A Markdown file. |
  | `csv` | A CSV file, one finding per line. |

  HTML reports can become heavy when many vulnerabilities are found.

- **`-o`, `--output` <OUTPUT_PATH>**

  Where to write the report. For the `html` format, it is a folder: Wapiti writes the page (named after the target and the date) and its assets into it, and keeps the previous reports already in that folder. For the other formats, it is the path of the file.

  Without `-o`:
  - HTML reports go to `~/.wapiti/generated_report/`;
  - other reports are written in the current directory, as `<host>_<MMDDYYYY_HHMM>.<format>`.

  At the end of the scan, Wapiti prints the path of the report.

  ```
  wapiti -u http://example.com/ -f json -o /tmp/example.json
  wapiti -u http://example.com/ -o /tmp/reports/
  ```

- **`-dr`, `--detailed-report` <LEVEL>**

  Adds the list of crawled URLs and forms to the report:

  - **1**: with the HTTP requests;
  - **2**: with the HTTP requests and the responses (headers and bodies).

  Level 2 can make the report very large.

### Suppressed Passive Alerts

Passive modules report the same kind of issue a limited number of times to keep reports readable. The reports give, for each category, how many similar alerts were left out (all formats except CSV).
