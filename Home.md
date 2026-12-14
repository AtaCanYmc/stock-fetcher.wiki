# stock-fetcher Wiki

`stock-fetcher` is a Python SDK, Typer CLI, and FastMCP stdio server for searching and downloading stock and openly licensed images across six built-in providers (plus third-party provider plugins).

- **Repository:** [AtaCanYmc/stock-fetcher](https://github.com/AtaCanYmc/stock-fetcher)
- **Documentation Site:** [atacanymc.com.tr/stock-fetcher](https://atacanymc.com.tr/stock-fetcher/)
- **Discussions:** [GitHub Discussions](https://github.com/AtaCanYmc/stock-fetcher/discussions)
- **Roadmap:** [ROADMAP.md](https://github.com/AtaCanYmc/stock-fetcher/blob/main/ROADMAP.md)

## Supported Providers

| Provider | Access Mode | Auth | Environment Variable | Keyless Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Pexels** | API / HTML | API only | `PEXELS_API_KEY` | `robots.txt`-compliant web fallback (`/search/<term>/` & `/search/videos/<term>/`) |
| **Pixabay** | API / HTML | API only | `PIXABAY_API_KEY` | `robots.txt`-compliant web fallback (`/images/search/<term>/`) |
| **Unsplash** | API / HTML | API only | `UNSPLASH_API_KEY` | `robots.txt`-compliant web fallback (`/s/photos/<slug>?license=free`, up to 20 free photos) |
| **Flickr** | HTML Scraper | No | None | Works out of the box (Creative Commons filter) |
| **Wikimedia** | MediaWiki API | No | None | Works out of the box (public domain & CC media) |
| **Openverse** | REST API | Optional | `OPENVERSE_API_KEY` | Public tier works without a key; token raises rate limits |

## Wiki Pages

- [[Getting Started|Getting-Started]] — Install, Python sync/async SDK, caching, and cursor pagination
- [[Keyless Web Search & Providers|Keyless-Web-Search-and-Providers]] — How keyless fallbacks, `robots.txt` checks, and offline HTML parsing work
- [[CLI Reference|CLI-Reference]] — `search`, `find`, `download`, `providers`, `keys`, `--include-license`, and download safety
- [[MCP Server Guide|MCP-Server-Guide]] — FastMCP stdio setup and structured JSON responses for AI agents
- [[License & Attribution|License-and-Attribution]] — Normalized `license`, `license_url`, `attribution`, and preserved `extra` metadata
- [[Provider Plugins|Provider-Plugins]] — Extending `stock-fetcher` with custom `ProviderClient` plugins
- [[Troubleshooting & FAQ|Troubleshooting-and-FAQ]] — Common errors, environment checks, and fixes
