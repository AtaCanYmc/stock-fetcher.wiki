# CLI Reference

Requires `pip install "stock-fetcher[cli]"` (or `stock-fetcher[all]`).

## Commands

| Command | Description |
| :--- | :--- |
| `stock-fetcher search PROVIDER TERM` | Search a single provider or `all` providers concurrently |
| `stock-fetcher find TERM` | Shorthand for `stock-fetcher search all TERM` |
| `stock-fetcher download URL` | Download an image URL safely to disk |
| `stock-fetcher providers` | List built-in and plugin providers, auth modes, and readiness |
| `stock-fetcher keys` | Inspect configured provider API key environment variables |
| `stock-fetcher version` | Show package version and runtime info |

## Key Options for `search` and `find`

```bash
# Default Rich table
stock-fetcher search unsplash "aurora borealis" --limit 5

# Opt-in license and attribution columns in table or CSV
stock-fetcher search openverse "lake" --limit 5 --include-license
stock-fetcher search openverse "lake" -f csv --include-license

# Machine-readable JSON (always includes license, license_url, attribution, extra)
stock-fetcher find "mountain" --limit 3 -f json

# Direct URLs only
stock-fetcher search wikimedia "matterhorn" -f urls

# Pagination and cache control
stock-fetcher search pexels "ocean" --page 2 --no-cache
```

## Download Security Invariants

`stock-fetcher download URL [-o DIR] [-n FILENAME]` enforces:
- HTTP/HTTPS schemes only.
- SSRF host validation blocking private, loopback, link-local, reserved, multicast, and unspecified IPs (revalidated on every redirect, max 5 requests).
- Path traversal defense confining the resolved destination inside `--output-dir`.
- 50 MiB size cap on declared and streamed bytes.
- Atomic replacement from a private temporary file so interrupted transfers never corrupt existing files.
