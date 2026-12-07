## Custom HTTP and DNS Endpoints

Some attack modules detect a vulnerability by making the target contact a server under your control: the target fetches a URL or resolves a domain name, and Wapiti checks afterwards that this happened. These servers are called *endpoints*.

| Module | Endpoint used |
|---|---|
| `ssrf` | HTTP endpoints |
| `xxe` | HTTP endpoints |
| `log4shell` | DNS endpoint |

By default Wapiti uses the public endpoints run by the Wapiti project: `https://wapiti3.ovh/` and `dns.wapiti3.ovh`.

### How the HTTP Endpoints Work

The SSRF module injects the URL of the **external endpoint** into the parameters of every URL and form. A vulnerable script fetches that URL, and the endpoint records the request. Once the module has finished, Wapiti asks the **internal endpoint** which requests were recorded, and reports the vulnerable parameters.

The XXE module works the same way with XML external entities. Its process is described in [doc/xxe_module.md](https://github.com/wapiti-scanner/wapiti/blob/master/doc/xxe_module.md).

### Why Set Up Your Own Endpoints?

- **Privacy**: the administrator of `wapiti3.ovh` does not look at the collected data, but it is better to keep it on your own infrastructure.
- **Detection**: the `wapiti3.ovh` domain is written in the source code of Wapiti, so intrusion detection systems can easily flag your scans.
- **Local networks**: a target on a local network may not reach the Internet. Your endpoint must then listen on an address of that network. For example:
  - **external endpoint**: `http://192.168.1.85/` (requested by the target)
  - **internal endpoint**: `http://127.0.0.1/` (requested by Wapiti, running on the same machine as the endpoint)

### Options

- **`--endpoint ENDPOINT_URL`**
  One URL used as both the external and the internal endpoint. The default is `https://wapiti3.ovh/`.
  ```bash
  wapiti -u "http://target.com/" --endpoint "http://192.168.1.85/"
  ```

- **`--external-endpoint EXTERNAL_ENDPOINT_URL`**
  The URL injected into the requests, that the **target** fetches if it is vulnerable.
  ```bash
  wapiti -u "http://target.com/" --external-endpoint "http://192.168.1.85/"
  ```

- **`--internal-endpoint INTERNAL_ENDPOINT_URL`**
  The URL that **Wapiti** queries to get the results. Wapiti checks that it can reach it before the scan, and stops if it cannot.
  ```bash
  wapiti -u "http://target.com/" --external-endpoint "http://192.168.1.85/" --internal-endpoint "http://127.0.0.1/"
  ```

Endpoint URLs must use `http` or `https`, include a host, and have no query string or fragment.

### Hosting Your Own HTTP Endpoint

The endpoint is a set of PHP scripts, in the [`endpoint/`](https://github.com/wapiti-scanner/wapiti/tree/master/endpoint) folder of the repository. To host it:

- copy the folder, including its `.htaccess` file, to the root of a web server running PHP;
- enable URL rewriting (`mod_rewrite` with `AllowOverride All` on Apache);
- make the `ssrf_data` and `xxe_data` folders writable by the web server.

The repository also provides `Dockerfile.endpoint`, which builds a ready-to-use Apache and PHP image:

```bash
docker build -t wapiti-endpoint -f Dockerfile.endpoint .
docker run -d -p 80:80 wapiti-endpoint
wapiti -u "http://target.com/" --endpoint "http://192.168.1.85/"
```

### DNS Endpoint (Log4Shell)

- **`--dns-endpoint DNS_ENDPOINT_DOMAIN`**
  The domain used by the `log4shell` module. The default is `dns.wapiti3.ovh`.

The module injects payloads such as `${jndi:dns://DNS_ENDPOINT_DOMAIN/<id>.l}`. A vulnerable Log4j makes the target send a DNS query for `<id>.l` directly to the DNS server at that address. Wapiti then asks the same server for the `TXT` record of `<id>.c`: the answer `true` means the target sent the query.

```bash
wapiti -u "http://target.com/" -m log4shell --dns-endpoint "log4shell.mydomain.com"
```

To use your own DNS endpoint, the domain must resolve to the IP address of a DNS server that behaves as described above: it records the queries for `<id>.l` and answers `true` to the `TXT` query for `<id>.c`. That server is not part of the repository. If it does not answer, the module stops and Wapiti prints an error.
