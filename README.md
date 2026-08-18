# Laer Health public docs

**Production:** [https://laerhealth.com/docs](https://laerhealth.com/docs)  
**Mintlify upstream:** `laerhealth.mintlify.dev` (proxied by Cloudflare Worker)

Decision record: [`docs/decisions/ADR-014-public-docs-stack.md`](../docs/decisions/ADR-014-public-docs-stack.md)

## Local preview

```bash
cd docs-portal
npm install
npm run dev
```

## Production setup

1. Mintlify project → repo `Laer-Health/main-laer-health-monorepo`, path **`docs-portal/`**.
2. Custom domain **`laerhealth.com`** with **Host at `/docs`** enabled in Mintlify.
3. Cloudflare Worker: [`laerhealth-website/cloudflare-workers/docs-mintlify-proxy.js`](../laerhealth-website/cloudflare-workers/docs-mintlify-proxy.js) on route `laerhealth.com/docs*`.

Full ops: [`docs/playbooks/PUBLIC_DOCS_PORTAL.md`](../docs/playbooks/PUBLIC_DOCS_PORTAL.md)

## Verify

```powershell
.\scripts\gcp\Verify-DocsPortalDns.ps1
```
