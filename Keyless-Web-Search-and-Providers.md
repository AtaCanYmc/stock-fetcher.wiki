# Keyless Web Search & Providers

## API Key Precedence

1. Explicit `api_key` argument (Python SDK) or `--api-key` flag (CLI)
2. Provider environment variable (`PEXELS_API_KEY`, `PIXABAY_API_KEY`, `UNSPLASH_API_KEY`, `OPENVERSE_API_KEY`)
3. Global fallback `STOCK_FETCHER_API_KEY` (CLI single-provider search)

When an API key is configured for Pexels, Pixabay, or Unsplash, the client uses the official REST API exclusively and never silently falls back to HTML scraping on `401`/`403` authentication errors.

## Keyless Web Fallbacks

When no API key is configured, `PexelsClient`, `PixabayClient`, and `UnsplashClient` delegate to their `robots.txt`-compliant web fallback clients:

- **Pexels (`PexelsWebClient`)**: Checks `https://www.pexels.com/robots.txt` via `Protego`, then fetches `https://www.pexels.com/search/<term>/` (photos) or `https://www.pexels.com/search/videos/<term>/` (videos via `search_videos()` / `asearch_videos()`). Enforces crawler rules such as `page=21..25`.
- **Pixabay (`PixabayWebClient`)**: Checks `https://pixabay.com/robots.txt`, then fetches `https://pixabay.com/images/search/<term>/`, filtering out sponsored ad links and placeholder assets.
- **Unsplash (`UnsplashWebClient`)**: Checks `https://unsplash.com/robots.txt`, then fetches `https://unsplash.com/s/photos/<slug>?license=free`, excluding paid Unsplash+ (`plus.unsplash.com`) and profile avatar images. Returns up to 20 free photos from the initial SSR listing (full multi-page pagination requires `UNSPLASH_API_KEY`).

All three web clients:
- Re-check `robots.txt` and same-origin path constraints on every redirect (`max_redirects=3`).
- Detect Cloudflare anti-bot challenges (`cf-mitigated: challenge` / HTTP 403 challenge HTML) without attempting bypass, raising `WebSearchBlockedError` (`ProviderSearchStatus.WEB_SEARCH_BLOCKED` in `asearch_all_detailed`).
- Never cache `no-store` or error responses.

## Offline HTML Parsing

All three web clients expose classmethods to parse saved search HTML offline:

```python
from pathlib import Path
from stock_fetcher import PexelsWebClient, PixabayWebClient, UnsplashWebClient

pexels_photos = PexelsWebClient.parse_images(Path("pexels.html").read_text(encoding="utf-8"))
pexels_videos = PexelsWebClient.parse_videos(Path("pexels_videos.html").read_text(encoding="utf-8"))
pixabay_photos = PixabayWebClient.parse_images(Path("pixabay.html").read_text(encoding="utf-8"))
unsplash_photos = UnsplashWebClient.parse_images(Path("unsplash.html").read_text(encoding="utf-8"))
```
