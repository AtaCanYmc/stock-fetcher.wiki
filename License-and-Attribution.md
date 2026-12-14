# License & Attribution

Images returned by `stock-fetcher` come from multiple platforms with **different license terms and attribution requirements**. For example, Openverse results can include `CC BY-NC-ND` (non-commercial, no derivatives) licenses, and Wikimedia Commons images frequently require attribution under `CC BY` or `CC BY-SA`.

## Normalized `StockImage` Fields

Every `StockImage` exposes three optional normalized fields alongside `extra`:

- `license`: Normalized license identifier (e.g. `"by-nc-nd 2.0"`, `"CC BY 4.0"`, `"Pexels License"`, `"Pixabay Content License"`, `"Unsplash License"`).
- `license_url`: Direct URL to the license deed or terms when available.
- `attribution`: Recommended attribution or credit string when available.
- `extra`: Preserves raw provider-specific metadata unchanged.

## Provider Mapping

| Provider | `license` | `license_url` | `attribution` |
| :--- | :--- | :--- | :--- |
| **Openverse** | `<license> <version>` (e.g. `by-nc-nd 2.0`) | Upstream `license_url` | Upstream `attribution` |
| **Wikimedia** | `LicenseShortName` (e.g. `CC BY 4.0`) | `LicenseUrl` | Stripped `Attribution` metadata |
| **Pexels** | `Pexels License` | `https://www.pexels.com/license/` | `Photo by <photographer> on Pexels` (when known) |
| **Pixabay** | `Pixabay Content License` | `https://pixabay.com/service/license-summary/` | `Image by <user> on Pixabay` (when known) |
| **Unsplash** | `Unsplash License` | `https://unsplash.com/license` | `Photo by <author> on Unsplash` (when known) |
| **Flickr** | `None` (verify individual CC license on `url_page`) | `None` | `None` |

## Surfacing in CLI and MCP

- **CLI**: Pass `--include-license` to `stock-fetcher search` or `stock-fetcher find` for `table` and `csv` output (`-f json` always includes all fields).
- **MCP**: `search_images` always returns structured JSON with `license`, `license_url`, `attribution`, and `extra`.
