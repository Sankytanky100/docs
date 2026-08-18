# docs-portal (standalone export)

Exported from `main-laer-health-monorepo` via `scripts/export_docs_portal_repo.py`.

Mintlify connects to this repo path as `contentDirectory: .` on branch `main`.

Protocol reference MDX is regenerated in the monorepo (`scripts/docs_portal/build_public_protocol_pages.py`)
and synced via submodule bumps.

## Dev

```bash
npm ci && npm run dev
npm run broken-links
```
