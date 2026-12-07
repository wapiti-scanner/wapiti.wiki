## HTTP and Network Options

These options control the HTTP requests sent by Wapiti: timeout, headers, user-agent and certificate checks. For proxies, see [Proxy usage](Proxy-Usage).

---

#### `-t` / `--timeout`: HTTP Request Timeout

Maximum time, in seconds, that Wapiti waits for a response. Decimals are accepted. The default is **10 seconds**. A request that takes longer is considered failed.

```
wapiti -u http://example.com/ --timeout 20
```

Increase it for slow targets. Some modules (time-based SQL injection, for example) also use this value to detect delays.

---

#### `-H` / `--header`: Set Custom HTTP Headers

Adds a header to every request sent by Wapiti. The value uses the usual HTTP format: name and value separated by a colon. The option can be used several times.

```
wapiti -u http://example.com/ -H "Authorization: Bearer <token>" -H "Custom-Header: Value"
```

For a bearer token you can also use `--jwt`, and for cookies `-C` (see [HTTP and web form authentication](HTTP-and-Web-Form-authentication) and [Cookie management](Cookie-management)).

---

#### `-A` / `--user-agent`: Set the User-Agent

By default Wapiti sends the User-Agent of a recent Firefox on Windows:

```
Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:128.0) Gecko/20100101 Firefox/128.0
```

Use `-A` to send another one, for example when the website blocks this browser or serves different content to mobile clients:

```
wapiti -u http://example.com/ --user-agent "Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X)"
```

---

#### `--verify-ssl`: Check TLS Certificates

By default Wapiti does not check TLS certificates, so it can scan websites with self-signed or expired certificates. With `--verify-ssl 1`, requests to a website whose certificate is not valid fail.

```
wapiti -u https://example.com/ --verify-ssl 1
```
