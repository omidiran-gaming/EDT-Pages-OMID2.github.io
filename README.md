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

## Authenticated Dual-Key IP Details (ipapi.is)

The Admin IP Details modal calls the authenticated Worker route `/api/ip-details`. The Worker verifies the existing Admin session and forwards the lookup to ipapi.is.

### API key placement

At the project owner's request, both ipapi.is API keys are intentionally embedded as constants in the public Worker source (`Omid-Edge-Panel-Worker-IPAPI-Dual-Key-v1.js`). They are therefore visible to anyone who can read the public repository/source. No Worker Secrets are required for these two API keys in this release.

The primary key is tried first. The secondary key is used only if the primary key is invalid/disabled or the provider is temporarily unavailable (network failure, timeout, or HTTP 5xx). The Worker does **not** switch keys for HTTP `429` / `ERR_QUOTA_EXCEEDED`, account restrictions/firewall bans, or invalid IP addresses. Keys on one ipapi.is account share quota, and rotating keys to bypass quota is not supported by the provider's Terms.

### Request flow

1. The browser sends the requested IP to same-origin `/api/ip-details` with its existing Admin session cookie.
2. The Worker validates the IP and Admin session before calling ipapi.is.
3. The primary key is tried first. The backup is tried only for a disabled/invalid primary key or a transient provider/network failure.
4. Provider errors are returned without fabricating data. Quota errors are returned as-is and are never bypassed.

No live Cloudflare deployment or remote API integration test is claimed by this package.


## IP lookup on Worker and Pages (v4)

The Admin page now calls `https://api.ipapi.is/` directly. It no longer depends on a same-origin `/api/ip-details` route, so IP lookup works when the panel is opened from a Worker domain, Cloudflare Pages, or GitHub Pages. ipapi.is documents wildcard CORS and the `key` query parameter for GET requests.

The two public keys are embedded in the Admin JavaScript by project-owner request. The backup is tried only when the primary key is invalid/disabled or a transient network/timeout/HTTP 5xx failure occurs. It is not tried for HTTP 429 or quota exhaustion. Publish this Pages package; no Worker update or new binding is required for this lookup path.
