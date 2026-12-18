## Attacking APIs

### Endpoints from a Swagger/OpenAPI File

Wapiti can read a Swagger or OpenAPI file and attack the endpoints it declares, with the parameters and request bodies (including JSON) it describes.

Use the `--swagger` option with a local path or a URL:

```bash
wapiti -u "http://target.tld/" --swagger /path/to/swagger.json
```

or

```bash
wapiti -u "http://target.tld/" --swagger "http://target.tld/api-docs/swagger.json"
```

The requests built from the file are added to the starting URLs, so Wapiti also crawls from them.

A file given by URL is downloaded up to 50 MiB. For a larger file, download it yourself and give its path. A URL without extension (`/openapi`) is accepted: Wapiti tells JSON from YAML by the content.

If the file cannot be used (download error, invalid JSON or YAML, schemas nested too deeply), Wapiti prints the reason and stops with exit code 2. The examples built from the schemas are bounded, so a file whose schemas reference each other many times cannot make the requests grow without limit.

Requests outside the scope are dropped, and Wapiti prints how many were left out. The scope is still set by `-u` and `--scope`: if the API is served from another path or host than the base URL, widen the scope, for example:

```bash
wapiti -u "http://target.tld/" --scope domain --swagger "http://target.tld/api-docs/swagger.json"
```

### Authenticating to the API

APIs often expect a token in a header:

- `--jwt TOKEN` sends `Authorization: Bearer TOKEN` with every request.
- `-H "Name: value"` sets any other header, for example an API key (see [HTTP and network options](HTTP-and-Network-Options)).

```bash
wapiti -u "http://target.tld/" --swagger swagger.json --jwt "eyJhbGciOi..."
wapiti -u "http://target.tld/" --swagger swagger.json -H "X-Api-Key: 0123456789"
```

See [HTTP and web form authentication](HTTP-and-Web-Form-authentication) for the other authentication methods.

### Without a Swagger File

- To attack a single endpoint receiving URL-encoded POST data, use `--data` with the `url` or `page` scope (see [Advanced crawling](Advanced-Crawling)).
- To record the requests sent by a client (a web front end, a mobile app...), route it through the intercepting proxy started with `--mitm-port` (see [Advanced crawling](Advanced-Crawling)). The values of JSON bodies are attacked one by one. Other raw bodies (XML, plain text...) are kept as they are, and only the query string of these requests is attacked by most modules.
