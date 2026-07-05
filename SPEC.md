# SPEC: kir-ydisk-connector

Yandex Disk → local raw sources connector for KIR.

## 1. Interface

CLI tool with commands:

```bash
# Authenticate with Yandex
kir-ydisk auth

# List files in a folder
kir-ydisk list [--path "/Knowledge Base/"]

# Sync a folder to local directory
kir-ydisk sync --path "/Knowledge Base/" --output ./raw-sources/

# Watch for changes continuously
kir-ydisk watch --path "/Knowledge Base/" --output ./raw-sources/
```

## 2. Authentication

### 2.1 OAuth 2.0 Flow

1. User registers a Yandex OAuth application at https://oauth.yandex.ru/
2. On `kir-ydisk auth`, opens browser for Yandex OAuth consent
3. Receives token with scope `cloud_api:disk.read`
4. Stores token in OS keychain (`keyring` library)

### 2.2 Token Management

- Yandex OAuth tokens may have expiration; check on each API call
- If expired, prompt re-auth
- Refresh token not guaranteed by Yandex — re-auth flow as fallback

## 3. File Discovery

### 3.1 Folder-based Sync

`--path "/Knowledge Base/"` — recursively lists all files using
[Yandex Disk REST API](https://yandex.ru/dev/disk/rest/):
- `GET /v1/disk/resources?path={path}` — list folder
- `GET /v1/disk/resources?path={path}&fields=_embedded.items` — recursive

### 3.2 Flat List

`--path "/" --flat` — all files from all folders as flat list.

### 3.3 Supported File Types

All file types supported — Yandex Disk stores files natively.
Common document types for KIR:
- `.md`, `.txt`, `.html`, `.pdf`, `.docx`, `.csv`

## 4. Sync Strategy

### 4.1 Incremental Sync

State tracked in `kir-sources.json` at output root:
```json
{
  "remote_path": "/Knowledge Base/",
  "last_sync": "2026-07-05T12:00:00Z",
  "files": {
    "/Knowledge Base/doc.pdf": {
      "name": "doc.pdf",
      "local_path": "Knowledge Base/doc.pdf",
      "remote_md5": "abc123def456...",
      "remote_modified": "2026-07-01T09:00:00Z",
      "local_md5": "abc123def456..."
    }
  }
}
```

Sync algorithm:
1. List all files in scope via Disk API (with `md5` field)
2. Compare `md5` with `kir-sources.json` entries
3. Download only files with changed md5
4. Remove local files no longer on Disk (if `--prune`)
5. Update `kir-sources.json`

### 4.2 Download

`GET /v1/disk/resources/download?path={path}` → temporary download URL → stream to local file.

## 5. Output Structure

```
./raw-sources/
├── kir-sources.json
├── Knowledge Base/
│   ├── document-1.pdf
│   ├── notes.md
│   └── Research/
│       └── paper.html
```

Preserves Yandex Disk folder structure. Filename conflicts resolved by appending `-2`, `-3`.

## 6. Watch Mode

`kir-ydisk watch`:
1. Poll Disk API every N seconds (default 60)
2. Compare `md5` hashes of all files in scope
3. On change → download updated file
4. Optional: use `/v1/disk/resources/last-uploaded` endpoint for quick change detection

## 7. Error Handling

| Condition | Behavior |
|-----------|----------|
| Auth expired | Prompt re-auth; store new token |
| Rate limit (429) | Retry-After header; exponential backoff |
| File too large (>500MB) | Skip with warning via `--max-size` flag |
| File deleted remotely | Skip, keep local copy (unless `--prune`) |
| Network error | Retry 3 times with 5s backoff; then skip |
| Path not found (404) | Error: "Path not found on Yandex Disk: {path}" |
| Insufficient permissions (403) | Error: "Access denied to: {path}" |

## 8. Implementation Notes

- Pure `requests` HTTP client — no Yandex SDK dependency needed.
- REST API base URL: `https://cloud-api.yandex.net/v1/disk/`
- All requests include `Authorization: OAuth {token}` header.
- `keyring` for cross-platform credential storage.
- Output files are immutable raw sources — KIR handles parsing downstream.
- No write/delete permissions on Disk needed.
- Async optional (aiohttp) for watch mode; sync otherwise.
