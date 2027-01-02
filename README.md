# sitescry

[![CI](https://github.com/maxkilla/sitescry/actions/workflows/ci.yml/badge.svg)](https://github.com/maxkilla/sitescry/actions/workflows/ci.yml)

sitescry fetches web pages and turns them into data, and tells you what got in the way. Point it
at a URL and it reports antibot, CDN rules, block pages, login walls, robots.txt, sitemaps and
rate limits, what the page is made of (framework, JavaScript need, embedded JSON, API endpoints,
the platform's own JSON API, the site's search), and ends with one strategy for getting the data
and the facts behind it. When you ask, it retries the page in headless Chrome and lets that
result decide the verdict.

It is the scraper too. `sitescry fetch` prints a page as HTML, visible text, DOM text, links,
Markdown, an accessibility tree, or one JSON object with its title, text, headings, links,
images, meta, JSON-LD and tables — all of it, or only the elements a CSS selector matches;
`sitescry parse` does the same from HTML on standard input; `--search` runs a query through the
site's own search and returns the result links; `fetch --browser` renders pages that need
JavaScript. `sitescry mcp` serves scan, search and fetch to agents over the Model Context
Protocol.

```text
$ sitescry https://shop.example/store
Strategy: use the platform API (use Shopify products.json at /products.json: it answers with JSON, no scraping needed)
```

One native binary, written in [Blood](https://github.com/anomalyco/blood), for Linux x86-64 and
macOS arm64. It began as a port of the Python
[scrapalyser](https://github.com/codesme34/scrapalyser).

## Contents

- [Quick start](#quick-start)
- [The verdict](#the-verdict)
- [What a scan looks like](#what-a-scan-looks-like)
- [What it checks](#what-it-checks)
- [Proving the verdict](#proving-the-verdict)
- [Many sites at once](#many-sites-at-once)
- [Searching a site](#searching-a-site)
- [Printing a page: fetch and parse](#printing-a-page-fetch-and-parse)
- [For agents: the MCP server](#for-agents-the-mcp-server)
- [Proxies and the private network](#proxies-and-the-private-network)
- [All options](#all-options)
- [JSON output](#json-output)
- [Build from source](#build-from-source)
- [Credits and license](#credits-and-license)

## Quick start

Each tagged release has a Linux x86-64 binary and an Apple silicon (arm64) macOS binary, each one
file with the Chrome helper built in:

```bash
tar -xzf sitescry-vX.Y.Z-macos-arm64.tar.gz    # or ...-linux-x64.tar.gz
sudo install sitescry /usr/local/bin/
```

The macOS binary has OpenSSL built in and needs no Homebrew. It isn't signed, so the first run may
need `xattr -d com.apple.quarantine sitescry` after a download in a browser.

Then scan a page:

```bash
sitescry https://example.com
```

To build from source instead, see [Build from source](#build-from-source).

### With an agent

`install.sh` fetches the release binary for this machine, checks its SHA-256 and puts it in
`~/.local/bin`. `--all` also gives every coding agent it finds the agent skill and the MCP server:

```bash
curl -fsSL https://raw.githubusercontent.com/maxkilla/sitescry/main/install.sh | sh -s -- --all
```

| Agent | `--agent` | Skill | MCP server |
|---|---|---|---|
| Claude Code | `claude` | `~/.claude/skills` | `claude mcp add --scope user` |
| Codex | `codex` | `~/.agents/skills` | `codex mcp add`, or `~/.codex/config.toml` |
| Gemini CLI | `gemini` | `~/.agents/skills` | `gemini mcp add --scope user`, or `~/.gemini/settings.json` |
| Cursor | `cursor` | `~/.agents/skills` | `~/.cursor/mcp.json` |
| GitHub Copilot (CLI, VS Code) | `copilot` | `~/.agents/skills` | `~/.copilot/mcp-config.json` |
| Kiro | `kiro` | `~/.kiro/skills` | printed for you to add |
| OpenCode, Windsurf/Devin, Goose, Cline, Roo Code, Amp, Zed, Warp and others | `agents` | `~/.agents/skills` | printed for you to add |

- `--all` picks each agent whose command or config folder is on the machine, and always the shared
  `~/.agents/skills`. An MCP entry already named sitescry is left alone, a config file is backed up
  to `.bak` before it changes, and a file with comments in it is not touched.
- `--agents-md FILE` adds a short sitescry section to an `AGENTS.md`-style file, for agents that
  read instructions but not skills.
- `--version vX.Y.Z` picks a release, `--bin-dir` another folder, `--no-binary` sets up agents
  for the sitescry already on `PATH`, `--skill DIR` puts the skill anywhere else.
- The skill, [`skills/sitescry`](skills/sitescry/SKILL.md), tells an agent when to scan, what to
  do for each verdict and which report fields to read. `npx skills add maxkilla/sitescry` installs
  it for any agent the [skills](https://github.com/vercel-labs/skills) CLI knows.

## The verdict

Every report ends in one of five strategies, with its reasons, most important first:

| Strategy | Text report | What it means |
|---|---|---|
| `platform_api` | use the platform API | The site's platform answers a public JSON API (Shopify, WordPress, WooCommerce, Ghost, Drupal, Squarespace). No scraping needed |
| `static_fetch` | static fetch OK | A plain HTTP request gets the data, in the HTML or in embedded JSON |
| `js_rendering` | needs JS rendering | The page needs a real browser: it is drawn by JavaScript with no data in the HTML, or a JavaScript challenge stands in front of it |
| `residential_ip` | needs residential IP | This IP is refused, or will be at volume: a firewall rule, an IP ban, a strict antibot, a page blocked some of the time |
| `blocked` | blocked, don't bother | A captcha that a person has to solve |

## What a scan looks like

A Next.js page whose data ships in the HTML:

```text
$ sitescry https://shop.example/old
URL: https://shop.example/old
Final URL: https://shop.example/ (1 redirect: 301 https://shop.example/old)
Response time: 7 ms (first byte 0 ms)
Status: 200
Strategy: static fetch OK (the page is drawn by JavaScript, but its data is embedded (JSON-LD (schema.org), Next.js (__NEXT_DATA__)); the site sends rate limit headers (limit 60))
Blocked: no
Antibot: none (all: )
CDN: none
Technology: Next.js
JS required: true
API endpoints: https://api.shop.test/v1/items
Embedded data: JSON-LD (schema.org) in script[type="application/ld+json"] (<1 KB; Product), Next.js (__NEXT_DATA__) in script#__NEXT_DATA__ (<1 KB)
robots.txt: allowed for / (crawl-delay: 2.0)
Sitemap: https://shop.example/sitemap-products.xml (1 valid, 2 declared in robots)
Sitemap contents: 2 URLs; newest lastmod 2026-12-20
Rate limit: detected (limit: 60, remaining: none, reset: none, retry-after: none, policy: none)
Login wall: none (login available: true)
Proxy: none
```

A page that a Cloudflare firewall rule refuses:

```text
$ sitescry https://shop.example/blocked
Status: 403
Strategy: needs residential IP (a firewall rule refuses this request by Cloudflare: a residential IP may pass)
Blocked: yes (firewall_rule, code 1020, cf-ray 8f6a1b2c3d4e5f61-LAX)
Antibot: Cloudflare (all: Cloudflare)
CDN: Cloudflare
...
```

These come from the local test site in `apps/sitescry/testdata`, with its address replaced by
`shop.example`. `--json` prints the same report as one object (see [JSON output](#json-output)).

## What it checks

- **Blocking**: captchas, JavaScript challenges, firewall rules, IP and country bans and rate
  limits, with the vendor's code and ray ID when the block page gives them.
- **Antibot and CDN, kept apart**: Cloudflare, Akamai, DataDome, HUMAN (PerimeterX), Imperva,
  Kasada, Sucuri, Wordfence and others. A site only behind a CDN reads `Antibot: none`. Antibots
  that check every client move the verdict to `residential_ip` even when the first page passed.
- **Technology**: Next.js, Nuxt, Shopify, WordPress, WooCommerce, Ghost, Drupal, Squarespace,
  Webflow and more.
- **Platform APIs**: one small request each (`limit=1` where the API takes it), and the verdict
  names the one that answered:

  | Platform | Tried |
  |---|---|
  | Shopify | `/products.json`, `/collections.json` |
  | WordPress | `/wp-json/wp/v2/posts`, at the API root the page links to |
  | WooCommerce | the Store API `/wp-json/wc/store/v1/products`, then the WordPress REST API |
  | Ghost | `/ghost/api/content/posts/` with the Content API key the theme puts on the page |
  | Drupal | `/jsonapi` |
  | Squarespace | the page with `?format=json` |

- **JavaScript**: whether the page is a shell drawn by scripts.
- **Embedded data**: JSON-LD, `__NEXT_DATA__`, Nuxt, Redux, Apollo, Remix and other state, each
  with the selector, size and schema types an extractor needs.
- **API endpoints** written in the page's scripts.
- **Bounce pages**: a meta refresh of 5 seconds or less is followed like a redirect; a slower one,
  or a script that sends the browser on, leads the verdict with where it goes.
- **robots.txt**: whether the scanned path is allowed, and the rule that decided it.
- **Sitemaps**: which exist, how many URLs the first holds, its newest `<lastmod>`, and whether
  that is over a year old.
- **Rate limits**: the headers a site sends. A 429 with a `Retry-After` of 10 seconds or less is
  waited out and asked again once; a 429 on robots.txt or a sitemap stops the side requests.
- **Login walls**, **redirects** and **timing**.

A blocked page gets no side requests: robots.txt, sitemaps, platform probes and search are
skipped.

## Proving the verdict

### Trying the page in Chrome

`--try-browser` (same as `--engine auto`) opens the page in Chrome too when the plain fetch is
blocked or the page needs JavaScript; `--engine browser` does it every time. Each try goes in the
report, and Chrome's result decides the verdict:

```text
Strategy: needs JS rendering (Chrome loaded the page (200) where the plain fetch was refused (403): scrape it with a real browser; plain fetch: a JavaScript challenge by Cloudflare must run in a real browser before the page shows)
Engines: static 403 (refused: js_challenge), browser 200 (passed)
Observed API: GET /api/products (200, application/json); 3 calls to other sites
```

- Chrome gets through where the plain fetch was refused: `js_rendering`.
- Chrome is refused too: `residential_ip`, since from this IP even a real browser fails. A captcha
  in Chrome is `blocked`.
- While Chrome has the page, its XHR and fetch calls are recorded (`observed_api`), the page's own
  site first. JSON endpoints there are named in the verdict, since calling them directly may skip
  the browser.
- `--screenshot shot.png` saves Chrome's window, the block page included.

Chrome uses this machine's own network, so `--engine auto|browser` takes no `--proxy`, cookies or
`--user-agent`. With `--allow-private-network` the plain fetch may reach a private address, but
Chrome still opens only public HTTPS pages. Chrome needs Python 3.11+, Playwright for Python and
Google Chrome on the machine; the helper script that drives it is built into the binary.

### Scanning again

One scan is one IP at one moment. `--repeat 3` scans the page three times, a second apart, and
says whether the answer holds:

```text
Strategy: needs residential IP (blocked in 1 of 3 scans: the site judges requests one by one, so one scan proves little; ...)
Repeat: 3 scans, blocked 1/3, verdict unstable (static_fetch, residential_ip, static_fetch)
```

The repeats fetch the page only, without robots.txt, sitemaps or probes.

## Many sites at once

```bash
sitescry --urls-from sites.txt --ndjson --workers 16 | jq -r 'select(.verdict.strategy == "platform_api") | .url'
```

- `--urls-from FILE` reads one URL a line (`#` starts a comment); `-` reads standard input.
- `--ndjson` prints each report as one line of JSON the moment its URL is done.
- `--save PATH` writes one report, `--save-dir DIR` one file per URL.
- `--fail-if-blocked` exits with status 3 when a page is blocked, for a CI check that a target can
  still be scraped.

Exit status: 0 on success, 1 on failure, 2 for a command line error, 3 for `--fail-if-blocked` and
a blocked page (a failure still gives 1).

## Searching a site

`--search QUERY` runs a query through the site's own search after the scan, with no browser:

```bash
sitescry https://shop.example/ --search "brake pads" --json
```

It looks for an OpenSearch description, a schema.org `SearchAction`, a GET search form on the
page, then the platform's usual search path (WordPress `/?s=`, Shopify `/search?q=`, Drupal,
Joomla, Webflow), and tries at most 3. The report gains a `search` object:

| Key | Meaning |
|-----|---------|
| `outcome` | `ok`, `no_results`, `no_search_found`, `blocked` or `failed` |
| `source` | `opensearch`, `schema_org`, `form` or `platform` |
| `search_url` | The search request that gave the outcome |
| `status` | Its HTTP status |
| `js_required` | Whether the result page looks like it needs JavaScript |
| `results` | Up to 25 `{title, url}` result links on the same site, outside navigation |
| `tried` | Every search request made, with its status, hit count and any error |
| `error` | Why there are no results, for `no_search_found`, `blocked` and `failed` |

`--respect-robots` skips a search page that robots.txt disallows. The exit code stays 0 when the
page was scanned; read `search.outcome` for the search itself.

## Printing a page: fetch and parse

`fetch` gets one page with sitescry's client (browser headers, cookies, redirects, the
private-network guard, the proxy) and prints it. `parse` does the same with HTML from standard
input (up to 100 MiB), using the URL only to resolve links, and makes no requests.

```bash
sitescry fetch https://example.com --dump text
sitescry fetch 'https://shop.example/search?q=pads' --select 'main a' --dump links
sitescry fetch https://shop.example/ --json         # title, text, headings, links, images, meta, JSON-LD, tables
sitescry parse https://shop.example/ --require h1 --markdown < page.html
sitescry fetch https://app.example/catalogue --browser --markdown
sitescry fetch https://blog.example/post --markdown --main-content     # without menus, side bars, header, footer
sitescry fetch https://docs.example/guide --markdown --accept-markdown # the site's own Markdown, if it has some
```

| Page option | What it does |
|---|---|
| `--dump html\|text\|content\|links\|json\|markdown\|accessibility` | Parsed HTML (default), visible text, DOM `textContent`, links, JSON, Markdown or the accessibility tree |
| `--json`, `--markdown`, `--accessibility` | Short for the `--dump` value of the same name |
| `--main-content` | Leave out menus, side bars, headers and footers, by what HTML and ARIA say about the parts of the page. For text, JSON, Markdown and accessibility |
| `--select CSS` | Print only the elements that match, even ones an inline style hides |
| `--require CSS` | Fail before printing if no element matches |
| `--output FILE`, `-o FILE` | Write to a file |
| `--browser` | `fetch` only: open the page in Chrome without a window and print the DOM it built |
| `--show-browser` | Like `--browser`, in a window, to pass a verification by hand |
| `--screenshot FILE` | With `--browser`, also save a PNG of Chrome's window |
| `--respect-robots` | `fetch` only: refuse a page that robots.txt disallows, and every page when robots.txt cannot be read (a 5xx or no answer) |
| `--accept-markdown` | `fetch` only, with Markdown: ask the site for Markdown of its own (`Accept: text/markdown`), and for HTML if it has no such page |

JSON, Markdown and accessibility treat an HTTP error, an antibot page or a verification page as a
failure (exit 1); the other formats print the page and warn on standard error. A page that only
sounds like a check of the visitor gets a warning. Text that an inline style hides is left out
unless a reader can open it. Control characters from a page or a server never reach a terminal:
text, Markdown, links and messages get a space for each, JSON escapes them, and HTML loses them
only when standard output is a terminal.

## For agents: the MCP server

`sitescry mcp` serves the scanner over the Model Context Protocol, one JSON-RPC message a line on
standard input and output, so an agent can ask "can I scrape this, and how?" before it spends a
browser on a site.

```json
{ "mcpServers": { "sitescry": { "command": "/usr/local/bin/sitescry", "args": ["mcp"] } } }
```

| Tool | Arguments | Returns |
|---|---|---|
| `scan` | `url`, optional `search`, `engine` (`static` by default, `auto`, `browser`) | The JSON report, ending in `verdict.strategy` with its reasons |
| `search` | `url`, `query` | The site's own search results, with the page's verdict |
| `fetch` | `url`, optional `format` (`markdown` by default, `text`, `content`, `links`, `json`, `accessibility`, `html`), `select`, `main_content` (`false` by default), `max_chars` (20000 by default, 0 for all) | The page without a browser |

`mcp` takes `--proxy`, `--timeout`, `--user-agent`, `--cookie`, `--cookies` and
`--allow-private-network`, which apply to every call. It keeps the addresses of a host for a
minute, as Chrome does, since an agent asks for the same few sites again and again.

## Proxies and the private network

- `--proxy`, or `$SITESCRY_PROXY`, takes a URL (`http`, `https`, `socks4`, `socks4a`, `socks5`,
  `socks5h`) or the shapes providers hand out: `USER:PASS@HOST:PORT`, `HOST:PORT:USER:PASS` and
  `HOST:PORT`. The host starts after the last `@`, so a password may hold `@` and `:`.
- A proxy that refuses the login says so: "the proxy refused the credentials (407)". The password
  never appears in a message.
- Private and loopback addresses (`127.0.0.1`, `169.254.169.254`, `10.0.0.0/8` and the rest) are
  refused in the URL, after every redirect (the page's and every side request's), and in every DNS
  answer before a connection is made. `--allow-private-network` lifts that.
- Through an HTTP proxy or `socks5h`, the proxy looks names up itself. sitescry looks each name up
  first and refuses one that resolves to a private address, or not at all, here; the proxy's own
  answer can still differ. `socks5` and `socks4` resolve locally and leave no such gap.
- Chrome goes through a local tunnel that checks every address it connects to.

## All options

| Option | Description |
|------|-------------|
| `--json` | Print JSON instead of the text report |
| `--ndjson` | One JSON report a line, printed as each URL finishes |
| `--search QUERY` | Run QUERY through the site's own search; results go in the report |
| `--engine static\|auto\|browser` | Which engines try the page (default `static`) |
| `--try-browser` | Same as `--engine auto` |
| `--screenshot FILE` | With Chrome, save a PNG of its window (one URL) |
| `--repeat N` | Scan each page N times (at most 20) and report whether the answer holds |
| `--proxy SETTING` | Send requests through a proxy (default: `$SITESCRY_PROXY`) |
| `--timeout SEC` | Time limit for each URL, page and side requests (default: 30) |
| `--workers N` | URLs scanned at the same time (default: 4) |
| `--urls-from FILE` | Scan the URLs in FILE too; `-` reads standard input |
| `--save PATH` | Write the report of a single URL to PATH |
| `--save-dir DIR` | Write one report per URL into DIR |
| `--user-agent TEXT` | User-Agent header (default: a Chrome-like one) |
| `--cookie "name=value"` | A cookie for each URL's site, for pages behind a login. Repeat it, or join several with `;` |
| `--cookies FILE` | A browser's cookies, as its JSON export or a cookies.txt; each goes only to its own domain |
| `--allow-private-network` | Allow private and loopback addresses |
| `--fail-if-blocked` | Exit with status 3 when a page is blocked |
| `--explain` | After each text report, print "How to get this page": concrete next steps |
| `--respect-robots` | With `--search` (and for `fetch`), ask for no page that robots.txt disallows |
| `--version`, `--help` | Print the version or the help |

`sitescry --help` prints the same list with the page options. `$SCRAPALYSER_PROXY` and
`$SCRAPALYSER_BROWSER_HELPER`, the names from before the rename, are still read when the new ones
are unset.

## Config file and environment

Defaults live in `$XDG_CONFIG_HOME/sitescry/config.toml` (or `~/.config/sitescry/config.toml`);
`$SITESCRY_CONFIG` points at a different file. It is one flat TOML table with these keys:

```toml
proxy = "http://user:pass@proxy:8080"
timeout = 30
workers = 4
user_agent = "MyBot/1.0"
allow_private_network = false
engine = "static"
respect_robots = false
fail_if_blocked = false
ndjson = false
cookies = "/path/to/cookies.txt"
```

Unknown keys, duplicate keys, tables and values of the wrong type are refused with a line number.
`SITESCRY_PROXY`, `SITESCRY_COOKIES`, `SITESCRY_USER_AGENT`, `SITESCRY_TIMEOUT`,
`SITESCRY_WORKERS`, `SITESCRY_ENGINE`, `SITESCRY_ALLOW_PRIVATE_NETWORK`,
`SITESCRY_RESPECT_ROBOTS`, `SITESCRY_FAIL_IF_BLOCKED` and `SITESCRY_NDJSON` override the file;
command line flags override both. Use `sitescry doctor` to check the config and the machine's
capabilities.

## Doctor

`sitescry doctor` says what this machine can do, before a scan needs it:

```
$ sitescry doctor
sitescry doctor 0.3.0

config    ok    /home/me/.config/sitescry/config.toml: timeout=12, workers=2
browser   ok    python 3.13.1, playwright 1.54, chrome at /usr/bin/google-chrome
network   ok    https://example.com/ answered 200 in 43 ms
proxy     ok    not set

all checks passed
```

- `config` — the config file reads (or why it does not).
- `browser` — Python 3.11+, Playwright for Python and a Chrome binary, which `--engine auto`,
  `--engine browser` and `fetch --browser` need.
- `network` — a public HTTPS page answers, through the configured proxy when one is set.
- `proxy` — the setting parses; its server form is shown, never its password.

`--check config,browser` runs only those checks, `--json` prints them as JSON, and `--strict`
(or a named check that failed) makes the exit status 1 instead of 0.

## JSON output

```json
{
  "schema_version": 1,
  "url": "https://shop.example/",
  "status": 200,
  "blocked": false,
  "antibot": { "detected": false, "name": null, "all": [] },
  "cdn": ["Cloudflare"],
  "technology": "Next.js",
  "embedded_data": { "detected": true, "sources": [{ "type": "Next.js (__NEXT_DATA__)", "selector": "script#__NEXT_DATA__", "size": 952320, "schema_types": null }] },
  "verdict": { "strategy": "static_fetch", "reasons": ["the page is drawn by JavaScript, but its data is embedded (Next.js (__NEXT_DATA__))"] },
  "attempts": [{ "engine": "static", "status": 200, "passed": true, "blocking": null, "note": null }],
  "observed_api": [],
  "repeat": null
}
```

The full report also has `final_url`, `redirects`, `timing`, `retry`, `blocking`, `platform_api`,
`client_redirect`, `js_required`, `api`, `robots_txt`, `sitemap`, `rate_limit`, `login_wall`,
`proxy`, `screenshot` and `search`. An error is `{"schema_version": 1, "url": ..., "error": ...}`.
`schema_version` goes up when a field is renamed or removed or changes meaning; a new field leaves
it as it is.

## Build from source

You need [Blood 0.0.30](https://github.com/anomalyco/blood), clang/lld (Clang 18+ or Apple
Clang 17+ on Apple silicon), OpenSSL with its headers
(Homebrew `openssl@3` on macOS, `libssl-dev` on Debian and Ubuntu) and Python 3 for the
integration test.

```bash
blood build sitescryapp.main -o /tmp/sitescry
```

Tests:

```bash
blood check
blood lint pkg/sitescry pkg/suffix pkg/dump pkg/mcp apps/sitescry
blood test pkg/sitescry pkg/suffix pkg/dump pkg/mcp apps/sitescry
sh apps/sitescry/testdata/integration.sh
```

The integration test runs against a local site, with block pages for each antibot vendor in
`apps/sitescry/testdata/blockpages` and a stand-in for Chrome. After editing the Chrome helper,
`apps/sitescry/sitescry-browser.py`, run `python3 tools/embed-browser-helper.py` to rebuild the
copy built into the binary; `$SITESCRY_BROWSER_HELPER` can name another copy to run instead.

## Credits and license

MIT (see `LICENSE`). sitescry began as a Blood port of the MIT-licensed Python
[scrapalyser](https://github.com/codesme34/scrapalyser), whose detection rules and test cases it
still builds on. `fetch`, `parse`, the page formats, the MCP message handling and the Chrome
helper come from [Vein](https://github.com/ferdiunal/vein) (last taken from Vein 0.8.0) and stay
under the Apache License 2.0 (`LICENSE-vein`, `NOTICE-vein`). The OpenAPI addresses, the tracker
and hosted-backend lists and the public-key rules of `observed_api` follow
[machine_internet](https://github.com/chetanty/machine_internet) (Apache License 2.0).

