# Provider Plugins

Built-in and third-party providers share the same `ProviderClient` / `HTTPProviderClient` lifecycle (input validation, pagination, caching, credential scoping, and retry handling).

## Writing a Custom Provider

```python
from typing import Any, Dict, List, Tuple
import httpx
from stock_fetcher import (
    ClientFactory,
    HTTPProviderClient,
    ProviderAuth,
    SearchRequest,
    StockImage,
)

class MyGalleryClient(HTTPProviderClient):
    name = "my-gallery"
    display_name = "My Gallery"
    access_mode = "REST API"
    api_key_env = "MY_GALLERY_API_KEY"
    auth = ProviderAuth.REQUIRED

    def build_request(self, query: SearchRequest) -> Tuple[str, Dict[str, Any]]:
        return "https://api.example.com/search", {
            "params": {"q": query.term, "limit": query.limit, "page": query.page},
            "headers": {"Authorization": f"Bearer {query.api_key}"},
        }

    def parse_response(
        self, response: httpx.Response, query: SearchRequest
    ) -> List[StockImage]:
        return [
            StockImage(
                id=str(item["id"]),
                source=self.name,
                url_page=item["page_url"],
                url_original=item["image_url"],
                title=item.get("title"),
                license=item.get("license"),
                license_url=item.get("license_url"),
                attribution=item.get("attribution"),
            )
            for item in response.json().get("items", [])
        ]

# In-process registration
ClientFactory.register(MyGalleryClient)
```

## Distributing via Entry Points

Declare the `stock_fetcher.providers` entry-point group in your package's `pyproject.toml`:

```toml
[project.entry-points."stock_fetcher.providers"]
my-gallery = "my_gallery_pkg.client:MyGalleryClient"
```

Once installed, `ClientFactory`, the CLI (`search`, `find`, `providers`, `keys`), and the MCP server discover the plugin automatically. See [docs/provider_plugins.md](https://github.com/AtaCanYmc/stock-fetcher/blob/main/docs/provider_plugins.md) for validation rules.
