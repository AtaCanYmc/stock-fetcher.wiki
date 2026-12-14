# MCP Server Guide

`stock-fetcher` ships a FastMCP stdio server (`python -m stock_fetcher.mcp.server`) for Claude Desktop, Cursor, and Antigravity.

Requires `pip install "stock-fetcher[mcp]"` (or `stock-fetcher[all]`).

## Client Configuration

```json
{
  "mcpServers": {
    "stock-fetcher": {
      "command": "python",
      "args": ["-m", "stock_fetcher.mcp.server"],
      "env": {
        "PEXELS_API_KEY": "OPTIONAL_KEY",
        "PIXABAY_API_KEY": "OPTIONAL_KEY",
        "UNSPLASH_API_KEY": "OPTIONAL_KEY",
        "OPENVERSE_API_KEY": "OPTIONAL_KEY"
      }
    }
  }
}
```

## Tool: `search_images`

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `provider` | `str` | required | Built-in or installed provider name (`pexels`, `pixabay`, `unsplash`, `flickr`, `wikimedia`, `openverse`) |
| `term` | `str` | required | Non-empty search query |
| `limit` | `int` | `5` | Clamped to `1..30` |
| `page` | `int` | `1` | 1-indexed page number |
| `cursor` | `str` | `""` | Optional deterministic pagination cursor |
| `api_key` | `str` | `""` | Optional explicit key; falls back to `<PROVIDER>_API_KEY` |

## Structured JSON Response

`search_images` returns structured JSON containing normalized license and attribution fields alongside provider-specific `extra` metadata:

```json
{
  "provider": "openverse",
  "term": "lake",
  "count": 1,
  "results": [
    {
      "id": "09340fad-dbfb-431e-8c72-78bfe8e92169",
      "source": "openverse",
      "url_page": "https://www.flickr.com/photos/75487768@N04/6859140105",
      "url_original": "https://live.staticflickr.com/7203/6859140105_5eb32202d9_b.jpg",
      "url_thumb": "https://api.openverse.org/v1/images/09340fad-dbfb-431e-8c72-78bfe8e92169/thumb/",
      "title": "lake",
      "author": "barnyz",
      "width": 1024,
      "height": 681,
      "license": "by-nc-nd 2.0",
      "license_url": "https://creativecommons.org/licenses/by-nc-nd/2.0/",
      "attribution": "\"lake\" by barnyz is licensed under CC BY-NC-ND 2.0. To view a copy of this license, visit https://creativecommons.org/licenses/by-nc-nd/2.0/.",
      "extra": {
        "license": "by-nc-nd",
        "license_version": "2.0",
        "license_url": "https://creativecommons.org/licenses/by-nc-nd/2.0/",
        "provider": "flickr",
        "attribution": "..."
      }
    }
  ]
}
```
