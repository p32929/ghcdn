# Changelog

What changed in GitHub CDN (ghcdn), newest first. ghcdn has no version numbers or releases yet, so changes are grouped by month.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-11

### Changed

- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## 2026-09

### Added

- Docs: a Sponsor button (Buy Me a Coffee) and a paid support section in the README.

### Fixed

- Docs: the contact email in the README pointed nowhere.

## 2025-08

### Added

- First version: paste a GitHub file or Gist link and get a CDN link you can use in a `<script>`, a `<link>` or a `fetch()`.
- Files are served with the right type and cached, so repeat loads don't go back to GitHub.
- Purge a cached file so a change shows right away.
- Runs anywhere that hosts Next.js.
