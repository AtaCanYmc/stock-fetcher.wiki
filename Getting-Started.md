# Getting Started

`stock-fetcher` requires **Python 3.10+**.

## Installation

```bash
# Base SDK only
pip install stock-fetcher

# SDK + CLI (Typer + Rich)
pip install "stock-fetcher[cli]"

# SDK + MCP stdio server
pip install "stock-fetcher[mcp]"

# Everything (SDK + CLI + MCP)
pip install "stock-fetcher[all]"
```

Homebrew (macOS / Linux):

```bash
brew tap AtaCanYmc/tap
brew install stock-fetcher
```

## Synchronous Python SDK

```python
from stock_fetcher import ClientFactory

client = ClientFactory.get("unsplash")
images = client.search("aurora borealis", limit=5)

for img in images:
    print(img.id, img.url_original, img.license, img.attribution)
```

Every provider returns `List[StockImage]` (Pydantic v2). `StockImage` supports attribute access (`img.url_original`), dictionary-style subscript access (`img["url_original"]`, `img["url"]` -> `url_page`), `.get()`, and `.to_dict()`.

## Asynchronous & Multi-Provider Search

```python
import asyncio
from stock_fetcher import ClientFactory

async def main():
    outcomes = await ClientFactory.asearch_all_detailed(
        "aurora borealis",
        providers=["wikimedia", "openverse", "unsplash", "pexels"],
        limit=3,
    )
    for name, outcome in outcomes.items():
        print(name, outcome.status.value, len(outcome.images))

asyncio.run(main())
```

## Response Caching

Both `MemoryCache` and `DiskCache` (default `~/.cache/stock-fetcher`, `0o700` dir / `0o600` files) honor HTTP `Cache-Control` freshness (`max-age` minus `Age`, skipping `no-store`/`no-cache`) and scope cache keys by provider, query, limit, page/offset, and credential hash.

```python
from stock_fetcher import ClientFactory, DiskCache

cache = DiskCache(default_ttl=3600)
client = ClientFactory.get("wikimedia", cache=cache)
results = client.search("matterhorn", limit=5)
```

## Deterministic Pagination & Cursors

```python
page1 = client.search_paginated("mountain", limit=5, page=1)
if page1.pagination.has_more and page1.pagination.next_cursor:
    page2 = client.search_paginated(
        "mountain", limit=5, cursor=page1.pagination.next_cursor
    )
```
