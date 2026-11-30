# Changelog

All notable changes to this project are documented in this file.

## [2026.11] - 2026-12-01

- November 2026 maintenance release (2026-12-01): documentation only, no code changes. Last code commit: 2026-09-02.
- Security: full-history secret scan (gitleaks) found no live secrets; Dependabot alerts and security-update pull requests are now on.
- Backup: full mirror of the repository verified on 2026-11-30.

## [2026.10] - 2026-10-12

- Public CDN-origin asset repo for the SkynetLabs GitHub-growth content pack: 29 cards in `cards/`, 12 pins in `pins/` and 12 files in `video/` (six shorts with matching covers), served through jsDelivr.
- October 2026 review: tree, README and history re-checked; no assets added, replaced or removed. Last asset commit is still 2026-09-01.
- Link check: skynetjoe.com resolves; the jsDelivr URLs in the README are templates and were not fetched individually. Standard Work with SkynetLabs section added.
- Known gaps: the README pins CDN URLs to `@main`, so any future asset change reaches already-queued posts immediately (no immutable versioned path); no LICENSE or CI; no package manifest so no version bump.

## [2026.09] - 2026-09-16

- Maintenance review of skynet-growth-assets — a public asset repo used as a CDN origin for the SkynetLabs GitHub-growth content pack (September 2026).
- Status: 29 social cards at 1080×1350 in `cards/`, 12 Pinterest pins at 1000×1500 in `pins/`, and 6 vertical shorts at 1080×1920 in `video/` each with a matching cover PNG. Assets are served through jsDelivr (`cdn.jsdelivr.net/gh/waseemnasir2k26/skynet-growth-assets@main/...`) rather than raw.githubusercontent.com, because raw GitHub returns `application/octet-stream` and social schedulers silently reject it.
- Reviewed September 2026: docs refreshed, CHANGELOG started, released as v2026.09. No assets added, replaced or removed.
- Known gaps: the README pins CDN URLs to `@main` rather than a tag, so any future asset change is picked up immediately by every scheduled post already referencing those URLs — there is no immutable versioned path for previously queued content.
- Repo hygiene: no LICENSE file (relevant here, since these are publicly hosted media) and no CI workflow. There is no package manifest, so no machine-readable version to bump.
