# Changelog

All notable changes to ActiveLens (GUI) are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/), and the project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`strip -S` before signing), and `make verify-release` refuses an
  archive that does.

## [0.8.1] - 2026-12-17

### Changed

- **Bundles `active-lens` v0.9.0** (was v0.8.0). Where daylight saving starts at
  the day's start hour, that day now begins at the change; in zones that skip
  midnight the timeline no longer hangs. A `storage.db_path` holding a `?` is
  used as written: until now the record went to a file named by the part before
  it, so with such a path the app starts a new record and the old one stays
  there. See the CLI's CHANGELOG.

## [0.8.0] - 2026-11-19

### Added

- **Last month** in the analysis window's period picker, left of *This month*:
  the whole of the month before the current one, resolved by the bundled CLI's
  `timeline --last-month`. The header names the month shown.

### Changed

- Bundles `active-lens` v0.8.0, which adds `timeline --last-month` /
  `report --last-month`.

## [0.7.0] - 2026-11-19

### Added

- **This month** in the analysis window's period picker: the current month from
  its first logical day through now, resolved by the bundled CLI's
  `timeline --month`. The header names the month shown, which just after
  midnight on the 1st (before the logical day begins) is still the previous one.

### Changed

- Bundles `active-lens` v0.7.0, which adds `timeline --month` / `report --month`.

## [0.6.1] - 2026-11-12

### Changed

- **Bundles `active-lens` v0.6.0: the totals and the timeline are read the same
  way.** The day and range totals read only the samples inside their window, so
  at a window's first and last minutes they could differ from the timeline by a
  brief visit (up to 2 minutes) or a no-input stretch (up to 10). They now agree
  about every instant, and a past day totals 24 hours. On a Mac that never
  sleeps almost nothing moves (checked on 125 days: operating and present
  identical, away up by 6 seconds).
- Where the record has a break longer than 48 hours — the Mac off for a long
  weekend — a day inside the break is counted as away whatever range it is shown
  in, and the timeline around the break reads as the whole record does. A record
  without such a break reads as before.

### Fixed

- A CLI call can no longer hang on a child that writes a lot to stderr. stdout
  was read to its end before stderr was touched, so a child filling the stderr
  pipe blocked while the app waited on stdout. (Not reachable with the bundled
  CLI, which writes a line at most.) Nor does a call wait indefinitely on a
  process the CLI left behind holding stderr.
- A debug build (`make run`) finds the CLI built in the sibling repository; the
  path it looked in predated the repository's move.

## [0.6.0] - 2026-11-11

### Changed

- **Bundles `active-lens` v0.5.0: a touch between two absences is not work.**
  Activity of at most two minutes with an away of ten minutes or more on both
  sides is counted as away. Thirty seconds at the keyboard three hours after you
  left used to turn those hours into a break and move the end of the session to
  that touch; it no longer does. **The figures change, history included**: on the
  record the engine change was designed against, there are fewer breaks (566 →
  511), two fewer sessions, and about 72 minutes less active time over 125 days.
  The menu bar shows a session resumed by such a touch and withdraws it once you
  have been away ten minutes. Set `work.brief_visit_minutes = 0` in the CLI's
  config for the previous numbers. See the engine's
  [ADR 0004](https://github.com/nlink-jp/active-lens/blob/main/docs/en/adr/0004-brief-visit.md).
- A misspelt key in the CLI's config is now an error shown in the popover,
  rather than a setting silently ignored.

### Fixed

- When the background recorder's state cannot be read, the line under the
  recording switch says so, instead of "Not recording (enable to track usage)" —
  which invited switching on a recorder that may already be running. The switch
  stays usable.
- The timeline's colours follow **Increase Contrast** when it is toggled with
  the analysis window open. The chart's marks are cached and were rebuilt only
  on a light/dark change, so they kept the old colours while the legend redrew.
- Day labels never land on two adjacent columns. With the labels thinned at a
  step of two, the forced label for the newest day sat right beside the one
  before it (reachable only with a period of 14 to 24 days, which the app does
  not offer today).

## [0.5.0] - 2026-11-11

### Changed

- **Bundles `active-lens` v0.4.0, which counts no input just before an absence
  as the absence.** The stretch between your last input and the display-sleep
  timer firing used to be counted as active time. It is now away when the
  display then stays off for a minute (up to 10 minutes of it by default). **Every
  figure this app shows changes, history included**: on the record the engine
  change was designed against, active time fell by 8.5%, breaks begin and days
  end about ten minutes earlier, and more absences count as breaks. The menu
  bar's active time steps back by up to ten minutes about a minute after you
  leave. Set `work.idle_before_away_minutes = 0` in the CLI's config for the
  previous numbers. See the engine's
  [ADR 0003](https://github.com/nlink-jp/active-lens/blob/main/docs/en/adr/0003-idle-before-away.md).

## [0.4.0] - 2026-11-11

### Changed

- **The analysis timeline paints each block as a gradient of its states, not
  minute-level segments.** A day holds a hundred-odd operating/present/away
  segments; drawn one by one they blended into unreadable stripes. Each work
  block is now one mark whose colour drifts between operating (green), present
  (blue) and away (gray) by their share of each half hour; a break is gray.
- **Every period fits the window; the timeline no longer scrolls sideways.** At
  90 days the columns narrow instead. The horizontal scroller was an overlay
  that was all but invisible, and scrolling carried the time axis and the legend
  off screen.
- The timeline takes the window's spare height (the work log keeps a fixed
  height and scrolls), day labels are horizontal, and the time axis uses 6-hour
  steps when a multi-day session stretches it.

### Fixed

- Day labels are actually thinned on long periods. Charts marks every category
  of a string axis whatever `values:` is given, so 30 and 90 days were labeled on
  every column.
- The release zip no longer carries AppleDouble (`._*`) entries: the app is
  zipped with `ditto --norsrc --noextattr`, so its signature survives unpacking
  with `unzip`. `make verify-release` refuses a zip that carries them.
- **The bundled-CLI check compares exactly, not as a substring.** `CLI_VERSION`
  was matched with `grep -F`, so a development build of the pinned version
  (`v0.3.1-3-g<sha>-dirty` against `v0.3.1`) passed, a pin that was not a release
  tag passed, and an empty pin passed everything — `grep -F ""` matches any
  output. The gate now requires the CLI to be present, the pin to be a release tag,
  and the version the binary reports to equal it.

## [0.3.2] - 2026-09-21

### Changed

- **Bundled CLI updated to active-lens v0.3.1**, which fixes sessions being
  reported a whole day late on a Mac kept awake for more than two days. The
  read that derives sessions started a fixed 48 hours before the window, which
  cuts a chain of day-boundary sessions in the wrong place; it now widens until
  it reaches a real break. The app shows what the bundled CLI derives, and a
  release build resolves its bundled copy first, so this build is the only way
  the fix reaches the app.

### Fixed

- **`make verify-release` now checks which CLI is inside the bundle.** It
  verified the notarization marker, the stapled ticket, the release zip and the
  linked SDK, but not the one thing that decides what the app shows: nothing
  compared `Contents/Resources/active-lens --version` against the CLI version
  the release claims to ship, so a bundle built against a stale binary passed
  every gate. `CLI_VERSION` in the Makefile now states it and the gate enforces
  it.

## [0.3.1] - 2026-09-17

### Fixed

- **The app rendered with the previous generation of window chrome** (square
  corners). macOS reads the SDK an app was linked against from
  `LC_BUILD_VERSION` to decide which design to draw, and since the Xcode 27 /
  Swift 6.4 toolchain `swift build` stamps that field with the deployment target
  instead of the SDK actually used — v0.3.0 shipped recording `sdk 14.0` where
  v0.2.2 records `sdk 26.5`. The release build now passes `-platform_version`
  explicitly, taking the deployment target from `Package.swift` so there is only
  one of it, and `make verify-release` refuses to release a bundle whose linked
  SDK is not the current one. Nothing else changed: same sources as v0.3.0.

## [0.3.0] - 2026-09-17

### Added

- **Shows a day-boundary cut.** With the CLI's `work.day_boundary = "strict"`
  (active-lens 0.3.0), a session running through the logical day boundary is cut
  there. The work log now marks a day whose work carried in or out, with a
  tooltip explaining it, and states the rule in its header; the popover explains
  a session that began at the boundary rather than when you sat down — which is
  why the menu-bar heading can restart mid-work. See
  [ADR 0002](docs/en/adr/0002-day-boundary-marks.md).
- Decodes `carried_in` / `carried_out` (day, timeline session; `carried_in` only
  on the now-session, which the boundary never cuts),
  `day_boundary` (timeline), and `day_start_hour` / `day_boundary` (status). All
  optional: with an older bundled CLI the app reads the absence as the previous
  behaviour and runs unchanged.

### Changed

- The bundled `active-lens` CLI is 0.3.0. Nothing in the display changes unless
  you set `work.day_boundary = "strict"` yourself.

## [0.2.2] - 2026-08-25

### Fixed

- Clicking a notification banner could start a second instance (two menu
  bar items, double polling): notificationd opens the app via
  LaunchServices by bundle identifier, and with more than one registered
  copy of the .app (dev build in `dist/`, `/Applications`) it may launch
  a different copy than the running one. The app is now single-instance
  at two layers: `LSMultipleInstancesProhibited` in Info.plist stops
  LaunchServices launches, and a startup guard exits with a stderr note
  when another instance is already running (covers direct binary exec
  and `open -n`)

## [0.2.1] - 2026-07-12

### Changed

- **Release archive renamed** to `active-lens-gui-<version>-darwin-arm64.zip`
  (was `ActiveLens-<version>-macos-arm64.zip`), per `nlink-jp/.github`
  CONVENTIONS.md §Release Archive Standard. The `.app` inside is still
  `ActiveLens.app`.
- Bundles `active-lens` **v0.2.1**.

Packaging-only release; no change to the app's behaviour.

## [0.2.0] - 2026-07-10

> Requires `active-lens` v0.2.0, which ships bundled inside the app.

### Changed

- **The menu bar now shows the session you are in, not "today".** The headline is
  the current session's active time, so it starts fresh when a new session opens
  (e.g. after a night's sleep) instead of carrying yesterday's evening across
  midnight. The logical day's total moved to a **Today** row in the popover. The
  popover also names a session as `paused` while you are briefly away, and only
  shows an end time once the session has closed. Backed by the new
  `active-lens now --json`. See
  [ADR 0001](docs/en/adr/0001-logical-day-timeline-and-hover.md).
- Chart offsets are measured from each logical day's start (`day_start_unix`)
  rather than from midnight, and the time axis is no longer clamped to 24 hours —
  an all-nighter filed under the day it began now draws in full. Axis labels still
  read in wall-clock time.
- Overnight sleep no longer draws as an away bar, because the engine stops
  emitting segments outside a session.
- The analysis window asks for `timeline --days N`; the app no longer computes
  date ranges, which the CLI's logical day boundary now owns.

### Added

- Hovering a timeline column shows a card with the **block** under the pointer:
  its kind (work / break), start, end, duration, and for work the
  operating/present split. Blocks rather than raw segments — at 260pt over ~13
  hours a two-minute segment is sub-pixel and cannot be aimed at.
- The work log marks a session that ended after midnight with `(+1)`, and names
  the session count on days with more than one.

## [0.1.0] - 2026-07-09

### Added — Phase 2 (menu-bar GUI)

- SwiftUI menu-bar app showing the current state + today's active time, a thin
  front-end over the bundled, signed `active-lens` CLI (`timeline` / `status`
  `--json`).
- Popover: today's **work session** — active time, start time, operating/present
  split, and breaks — plus a live recording indicator and a **Record in
  background** switch that installs/removes the login-time launchd agent.
- Analysis window: a calendar-style **work timeline** (one column per day, time
  down each column, colored by state, morning at top) over a dense 7 / 30 / 90
  day range (empty days shown), plus a per-day work-log list. Swift Charts.
- Secure CLI resolution: the bundled signed binary is the trust anchor; a
  `$ACTIVE_LENS_BIN` override is honored only in DEBUG builds.
- Resilient decoding: tolerates null/empty JSON arrays from the CLI.
- Developer ID signed + notarizable `.app` (Hardened Runtime), with the CLI
  bundled in `Contents/Resources`.

[Unreleased]: https://github.com/nlink-jp/active-lens-gui/compare/v0.8.1...HEAD
[0.8.1]: https://github.com/nlink-jp/active-lens-gui/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/nlink-jp/active-lens-gui/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/nlink-jp/active-lens-gui/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/nlink-jp/active-lens-gui/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/nlink-jp/active-lens-gui/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/nlink-jp/active-lens-gui/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/nlink-jp/active-lens-gui/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/nlink-jp/active-lens-gui/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/nlink-jp/active-lens-gui/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/nlink-jp/active-lens-gui/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/nlink-jp/active-lens-gui/compare/v0.2.1...v0.2.2
[0.2.0]: https://github.com/nlink-jp/active-lens-gui/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/nlink-jp/active-lens-gui/releases/tag/v0.1.0
