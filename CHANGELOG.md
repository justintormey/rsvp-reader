# Changelog

This project follows [Semantic Versioning](https://semver.org/).

## [1.0.3] - 2026-12-06

### Added
- Page views are now counted by the household's self-hosted, cookieless GoatCounter (`ugh.8a9s.com`). The standard two-line tag sits in `<head>` of `index.html`; views report under `demo.justintormey.com/rsvp-reader`. A demo start (the first tap, click or key press of a visit) arrives through the counter script itself, so the page carries no event code. The reader itself is unchanged.

## [1.0.2] - 2026-12-04

### Fixed
- Your place is saved with every word, so closing the page while it reads no longer loses it. It used to be saved only on pause, bookmark or closing settings.

## [1.0.1] - 2026-12-04

### Fixed
- Clicking the reading area with a mouse starts and pauses, the same as a tap.
- The label at the top left says READING while it reads and DONE at the end. It used to stay on PAUSED once text was loaded.

## [1.0.0] - 2026-08-18

SemVer baseline established.

- 2026-07-18: Initial commit — Flash Reader RSVP speed reader formalized into a repo (originally built in the claude.ai web interface as a downloaded HTML file). ORP-pivot word display, phantom-word peripheral context, `@rsvp` directive format with chapter table of contents, gesture + keyboard controls, localStorage persistence.
- 2026-07-18: Deployed live to demo.justintormey.com/rsvp-reader/ via the shared `justintormey.com` S3/CloudFront deploy pattern.
- Single-file vanilla HTML/CSS/JS, no build step, no backend; live and in real use, so baselined at 1.0.0.
