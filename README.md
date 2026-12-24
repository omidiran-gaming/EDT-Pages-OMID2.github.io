# OMID-EDGE PANEL — Cloudflare Pages UI Edition (Full Audit v4)

This package is the full UI-audit refresh of the OMIDIRAN Pages interface. The primary panel palette is OMID violet/cyan, and user-visible interface copy is English.

## v4 full-audit changes

- Audited the five primary HTML pages for visible CJK text and text-bearing attributes; none remain in the static interface.
- Added CJK-safe display handling for dynamic SubAPI/path-preset labels, public IP/location fields, proxy metadata, provider messages, and the external optimization-tool catalog.
- Replaced inherited generic blue/indigo primary accents in links, buttons, selectors, helper dialogs, verification states, and local optimization tools with the OMID palette.
- Preserved semantic green success, amber warning, and red error states. Official Cloudflare and Google logo colors remain unchanged.
- Kept the login progress animation and green `Access Granted` state.

## Bundled UI data

- `data/omid-node-config.json` — English display labels and descriptions; backend-facing schema property names are intentionally unchanged.
- `data/omid-faq.json` — 10 locally bundled English FAQs.
- `locations` — 298 location records with English city and region names; coordinates, country codes, and technical identifiers are preserved.

## Deploy

Upload the contents of this repository to the target GitHub repository and connect that repository to Cloudflare Pages with the existing deployment settings. Keep the existing Worker/backend, `ADMIN` secret, KV binding, and runtime bindings unchanged.

## Compatibility and provenance

- Chinese-named keys in `admin/config.json` and `data/omid-node-config.json` are internal data/backend schema keys, not UI labels. They remain unchanged for Worker compatibility.
- Developer comments and historical log entries can retain source-language text; these are not part of the rendered UI.
- Third-party subscription, IP/proxy list, DNS, and public-data endpoints remain operational dependencies. Their URLs are not replaced without a working authorized alternative.
- Keep `LICENSE` and `THIRD-PARTY-NOTICES.md` with every distribution. Branding changes do not transfer authorship of upstream code.

## Validation status

Inline JavaScript syntax, JSON parsing, static visible-text/attribute scans, selected dynamic display guards, brand-token checks, and ZIP integrity are validated locally. No live Cloudflare deployment or remote API integration test is claimed.

## Authenticated IP Details (ipapi.is)

The IP Details modal calls the same-origin Pages Function at `/api/ip-details`. The function forwards lookups to ipapi.is using a server-side bearer token; the key is never embedded in browser JavaScript.

### Configure the API key

1. In the Cloudflare Dashboard, open **Workers & Pages** and select this Pages project.
2. Open **Settings → Variables and Secrets** (or **Settings → Environment variables**, depending on the dashboard layout).
3. Add a **Secret** named `IPAPI_API_KEY` and paste the newly rotated ipapi.is key as its value.
4. Add it for the **Production** environment, and for **Preview** too if you test preview deployments.
5. Redeploy the Pages project so the Function receives the secret.

Do not put the key in `admin/index.html`, a `.env` file committed to GitHub, `wrangler.toml`, or any public repository. The previous key shared in chat should be revoked/rotated before using this package.

The function uses `Authorization: Bearer <key>`, as documented by ipapi.is. The browser only calls `/api/ip-details?q=...` on the same origin.
