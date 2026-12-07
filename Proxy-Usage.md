## Proxy Usage

Wapiti can send its requests through a proxy, for example to go through a corporate proxy, to inspect the traffic with an intercepting tool such as Burp Suite or ZAP, or to hide your address.

> This page is about **outgoing** proxies. To make Wapiti record the traffic of your own browser, see the `--mitm-port` option in [Advanced crawling](Advanced-Crawling).

### Available Options

- **`-p`, `--proxy` <PROXY_URL>**

  Sends HTTP and HTTPS requests through the given proxy. The URL must include the protocol scheme, one of:

  - `http`
  - `https`
  - `socks` or `socks5` (SOCKS version 5)

  Examples:
  ```
  wapiti -u http://example.com/ -p http://proxy.example.com:8080/
  wapiti -u http://example.com/ -p socks5://127.0.0.1:1080/
  ```

  To review the requests of Wapiti in Burp Suite or ZAP, use their listener as proxy (`-p http://127.0.0.1:8080/`). Wapiti does not check certificates by default, so the certificate of the intercepting tool is accepted.

- **`--tor`**

  Sends the requests through the Tor network. It is the same as `-p socks5://127.0.0.1:9050/`, so a Tor service must be running and listening on port 9050.

  ```
  wapiti -u http://example.com/ --tor
  ```

The proxy is also used by the intercepting proxy of `--mitm-port` and by the headless crawler: the browser goes through Wapiti, which forwards the traffic to your proxy.
