### Welcome to the Wapiti Wiki

**Wapiti** is an open-source web vulnerability scanner written in Python. It audits the security of websites and web applications through "black-box" testing: it does not need the source code of the application. Wapiti crawls the website to find URLs and forms, then injects payloads to detect vulnerabilities.

Wapiti only detects vulnerabilities. It is not an exploitation framework.

---

### What Can Wapiti Be Used For?

- **Crawling websites**: Wapiti follows links and submits forms to find the attack surface. It can also crawl JavaScript-heavy websites with a headless Firefox, or record the traffic of your own browser through its intercepting proxy (see [Advanced crawling](Advanced-Crawling)).

- **Detecting vulnerabilities**: active attack modules send payloads (SQL injection, XSS, command execution, file disclosure, SSRF, XXE, etc.) and passive modules analyse the responses (security headers, cookie flags, information disclosure, etc.). To see every module, run:
  ```
  wapiti --list-modules
  ```

- **Testing authenticated areas**: HTTP authentication (basic, digest, NTLM), login forms, cookies, JWT tokens, Selenium IDE scenarios or custom Python scripts (see [HTTP and web form authentication](HTTP-and-Web-Form-authentication)).

- **Testing APIs**: Wapiti can read a Swagger/OpenAPI file to attack the endpoints it declares (see [Attacking APIs](Attacking-APIs)).

- **Reporting**: after the scan, Wapiti writes a report in HTML, JSON, XML, TXT, CSV or Markdown (see [Configuring reports](Configuring-reports)).

---

### Getting Started

Wapiti requires Python 3.12, 3.13, 3.14 or 3.15. Install it with pip, preferably in a virtual environment (see [Installation](Installation)):

```
pip install wapiti3
```

Then start a scan:

```
wapiti -u http://example.com/
```

The [Basic usage](Basic-usage) page explains the scan scope and the output. The other pages, listed in the sidebar, cover every option.

---

### More Information

- [Wapiti website](https://wapiti-scanner.github.io/)
- [Changelog](https://github.com/wapiti-scanner/wapiti/blob/master/doc/ChangeLog_Wapiti)
- [FAQ](https://github.com/wapiti-scanner/wapiti/blob/master/doc/FAQ.md)
- [Bug reports and feature requests](https://github.com/wapiti-scanner/wapiti/issues)
