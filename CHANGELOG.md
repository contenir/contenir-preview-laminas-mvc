# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.2] - 2026-12-23

### Fixed

- `PreviewListener` marks the response of a preview only when it opened that preview itself (it sets the MvcEvent's
  `contenir_preview_opened` parameter), where it marked every response while a preview was active. A renderer that opens
  a preview for its own purposes, such as the SEO check's, no longer has the protocol's headers and the "Preview" badge
  put on the page it reads.

## [0.2.1] - 2026-12-23

### Fixed

- `TargetMatcher` gives a handler its route at the address the request is at, less the application's base URL, where it
  gave it the preview endpoint always. A preview is unchanged, since its request is at the endpoint. A renderer that moves
  the request to the record's public path before it prepares the target, as the SEO check's does, now has the handler
  dispatched there, so the page sees its own address for its canonical, share URL and breadcrumbs.

## [0.2.0] - 2026-12-23

### Changed

- Requires `contenir/contenir-preview` ^0.3, whose tokens are signed and checked by `contenir/contenir-site-token`. The
  tokens, the order of the checks and every refusal's status and wording are unchanged, so the module opens a preview
  as it did. Replay guards are contenir-site-token's (`Contenir\SiteToken\Replay`), which the tests use.
- `minimum-stability` is `dev`, preferring stable, as contenir-preview-mezzio's is, because contenir-preview 0.3 requires
  `php-db/phpdb` ^0.6, which has no stable release.

## [0.1.0] - 2026-10-22

### Added

- A Laminas MVC module that renders the Contenir CMS's previews: it opens a
  post to `/api/resource/preview` before routing, turns it into a visit to the
  page that shows the record, which the application routes and renders as it
  always would (every route listener included), and answers with the
  protocol's headers and a visible "Preview" badge.
- The services contenir-preview's `ConfigProvider` builds from the
  `contenir_preview` configuration, registered with the application's: each
  section's resolver a path, a named route, or a resolver service, which may
  dispatch a handler without routing.
- A `preview()` view helper and controller plugin for laying the preview's
  values over the record a page loads.
- Page caches stand aside for a preview: the module triggers
  `pagecache.disable` and marks the request `Cache-Control: no-cache, no-store`.
- Requires contenir-preview 0.1.0 or later, so a site installs the renderer
  from released packages alone.
