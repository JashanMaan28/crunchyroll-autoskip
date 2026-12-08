# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.1.3] - 2026-11-19

### Changed

- The countdown button and the popup build their icons with DOM calls instead
  of HTML strings. Nothing looks different; this clears the warnings from
  Mozilla's add-on linter ahead of the Firefox Add-ons submission.

## [1.1.2] - 2026-11-19

### Changed

- The extension is now called "Autoskip for Crunchyroll" everywhere. The
  browser's extension list used to show "Crunchyroll Autoskip". Its
  description now says it's unofficial.

### Added

- A [privacy policy](PRIVACY.md).
- Chrome Web Store images in `store/`.

## [1.1.1] - 2026-11-15

### Fixed

- "Uncaught TypeError: Cannot read properties of undefined (reading
  'sendMessage')" after the extension was reloaded or updated while a
  Crunchyroll tab was open. The old copy of the script now notices it has
  been cut off and removes itself instead of throwing.

### Changed

- Open Crunchyroll tabs pick up the extension right after it's installed or
  updated, without a page refresh. This needs the `scripting` permission and
  access to `www.crunchyroll.com` (which the extension already had through its
  content script).

## [1.1.0] - 2026-11-14

### Added

- Custom skips. Mark any part of an episode to skip with `Alt+Shift+M` (once at
  the start, once at the end) or from the popup with **Mark a part to skip**.
  Marks apply to every episode of the show, placed relative to the nearest
  known point (end of the credits, start of the preview, end of the episode),
  or to a single episode.
- One-click **After credits → Skip** in the popup. The credits then go straight
  to the next episode instead of playing the post-credits scene.
- New openings play once: the opening plays the first time you watch a show
  and on every episode 1 (and on a new season when the page shows it), then is
  skipped. Can be turned off.
- Skip zones are shaded on the player's seek bar. Can be turned off.
- Weekly recap in the popup: time saved this week, a bar per day, and the top
  shows.
- Firefox support (128+). `npm run build` produces Chrome and Firefox packages
  in `dist/`.
- The per-show rules list now covers custom skips as well as exceptions.

### Changed

- The countdown button is slimmer, closer to Netflix's.
- A skip that ends right where a custom mark starts continues through it in
  one countdown.
- Stats now record which show and episode each skip came from.

## [1.0.0] - 2026-11-14

### Added

- Netflix-style countdown button that skips the intro, recap, credits and
  preview, using Crunchyroll's own skip timestamps, with a fallback to the
  player's skip buttons.
- Smart credits: plays a post-credits scene when there is one, otherwise goes
  straight to the next episode.
- Per-show exceptions, binge limit, sleep timer, time-saved stats and keyboard
  shortcuts.
- Settings popup with an episode timeline.

[Unreleased]: https://github.com/JashanMaan28/crunchyroll-autoskip/compare/v1.1.3...HEAD
[1.1.3]: https://github.com/JashanMaan28/crunchyroll-autoskip/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/JashanMaan28/crunchyroll-autoskip/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/JashanMaan28/crunchyroll-autoskip/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/JashanMaan28/crunchyroll-autoskip/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/JashanMaan28/crunchyroll-autoskip/releases/tag/v1.0.0
