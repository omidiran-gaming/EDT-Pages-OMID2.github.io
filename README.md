# OMID-EDGE PANEL — Pages UI Edition

**OMIDIRAN · Free For All**

This package applies the OMID-EDGE PANEL product identity to the Pages UI while preserving the destination application's existing runtime behavior and third-party integrations.

## Branding changes

- Unified the visible product name as **OMID-EDGE PANEL** across Admin, Login, configuration-error pages, page titles, subscription defaults, and QR export filenames.
- Replaced the old upstream social/profile links in the Admin header with the OMIDIRAN GitHub and Telegram links.
- Pointed version checks, source-copy, changelog, and Pages archive references to the OMIDIRAN repository.
- Replaced user-facing “EdgeTunnel Worker” update messages with “OMID-EDGE Worker”.

## Preserved behavior

- Existing Admin element IDs, routes, forms, and application scripts.
- Login and authentication logic.
- Existing API paths, protocol identifiers, Cloudflare host configuration, and third-party service endpoints required by the current features.
- Historical log records in `admin/log.json` were not rewritten.

## External service dependencies

This release intentionally keeps third-party service hosts and datasets that the existing features use (for example subscription conversion, preferred-IP/ProxyIP, DNS, and external configuration lists). They are integrations, not product branding; replacing them with made-up OMIDIRAN endpoints would break functionality.

## License and provenance

The application core is a modified derivative of the upstream EdgeTunnel project and is distributed under **GNU GPL-2.0**. The upstream copyright/license notices are retained in `LICENSE` and `THIRD-PARTY-NOTICES.md`. OMIDIRAN branding does not claim original authorship of the upstream core.

## Upload

Upload the ZIP contents to the root of the target GitHub repository. The built-in update links now expect the public `main` branch of `https://github.com/omidiran-gaming/Omid-Edge-Panel` and these root paths: `worker.js` and `CHANGELOG`.

This is a static UI/configuration package. Local checks do not replace a live Cloudflare deployment test.
