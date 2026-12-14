# Troubleshooting & FAQ

### `stock-fetcher` still reports `Pexels requires an API key` on a local checkout

Check which binary your shell resolved:

```bash
command -v stock-fetcher
```

If an older global install is shadowed ahead of your virtualenv, run `.venv/bin/stock-fetcher` or activate your virtualenv (`source .venv/bin/activate`).

### `WebSearchBlockedError` on keyless search

Keyless web fallbacks strictly respect `robots.txt` and never bypass anti-bot challenges:
- On Pexels, `robots.txt` disallows pages `21..25` and certain spam query patterns.
- If a provider serves a Cloudflare anti-bot challenge (`cf-mitigated: challenge`), `stock-fetcher` stops and raises `WebSearchBlockedError`.
- Fix: configure an official API key (`PEXELS_API_KEY`, `PIXABAY_API_KEY`, `UNSPLASH_API_KEY`), parse saved HTML offline via `parse_images()`, or use `wikimedia` / `openverse` / `flickr`.

### `AuthenticationError` even though keyless fallback exists

When an API key is explicitly passed or set in the environment, `PexelsClient`, `PixabayClient`, and `UnsplashClient` use the REST API exclusively and surface `401`/`403` errors instead of silently falling back to HTML. Unset the invalid key or provide a valid one.

### Missing CLI or MCP dependencies

Install the appropriate extra:

```bash
pip install "stock-fetcher[cli]"
pip install "stock-fetcher[mcp]"
pip install "stock-fetcher[all]"
```

### Reporting Security Issues

Do not post credentials or security vulnerabilities in public issues or discussions. Follow [SECURITY.md](https://github.com/AtaCanYmc/stock-fetcher/blob/main/SECURITY.md).
