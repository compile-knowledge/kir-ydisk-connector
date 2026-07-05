# kir-ydisk-connector

Source connector: Yandex Disk → local raw sources for KIR.

## What

Fetches documents from Yandex Disk into a local directory for ingestion by the
[KIR compiler](https://github.com/compile-knowledge/kir).

Watches for changes and re-fetches updated files — acts as a bridge between
cloud storage and the KIR compilation pipeline.

## Architecture

```
Yandex Disk
    │
    ▼
kir-ydisk-connector  (fetch + sync)
    │
    ▼
Local raw sources  →  KIR Compiler
```

## Input

- Yandex Disk folder path (e.g., `/Knowledge Base/`)
- Yandex OAuth token

## Output

- Local directory of raw source files (mirror of selected Disk content)
- Sync manifest (`kir-sources.json`) tracking file state for incremental fetch

## Key Design Decisions

1. **Mirror, not streaming** — downloads files locally; KIR works on local filesystem
2. **Incremental sync** — uses Yandex Disk API's `md5` hashes to detect changes
3. **Format support** — downloads native format; conversion to Markdown is handled by input adapters
4. **Flat or nested** — preserves Yandex Disk folder structure locally
5. **Authentication** — OAuth 2.0; token stored in OS keychain

## Dependencies

- Python 3.13+
- requests (HTTP client)
- keyring (credential storage)

## Status

**Stub** — this repository contains the architectural specification.
Implementation is pending (post-M3).

See [SPEC.md](SPEC.md) for the detailed specification.
