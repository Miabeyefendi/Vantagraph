# Changelog

Every released version of Vantagraph, newest first. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

[README](https://github.com/Miabeyefendi/Vantagraph#readme) · [Releases](https://github.com/Miabeyefendi/Vantagraph/releases)

---

## [5.1.8](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.1.8) - 2026-12-20

Spotify 1.3.14 fixes. Checked on Spotify `1.3.14.3042` with Spicetify `2.46.7`.

### Fixed

- Volume+ did not show up (no `%` button, no scroll wheel volume): Spotify now gets the slider's class name late,
  and the extension kept waiting for it.
- Repeat and shuffle flashed their previous icon after a click: Spotify redraws them new, old, new within 200 ms.
  The first new icon is now held until that is over.
- The All / Music / Podcasts chips floated over the covers while scrolling Home. They have a backdrop and a soft
  shadow again.

## [5.1.7](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.1.7) - 2026-12-05

Two layout fixes. Checked on Spotify `1.3.12.2781` with Spicetify `2.46.7`.

### Fixed

- Home feed cards ("More like ...", "Made for you") cut off their button row: Spotify slides the card footer down by
  56px until hover, and the theme only held its height open. The footer now stays in place, with the same gap under
  the buttons as above the title.
- The theme's two top bar buttons showed through Spotify's full screen view, off line with its own controls. They now
  sit behind it like the rest of the top bar.

## [5.1.6](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.1.6) - 2026-12-05

Spotify 1.3.12 and a faster class mapper. Checked on Spotify `1.3.12.2781` with Spicetify `2.46.7`: panels,
player bar, hearts and 37 pages look the same as on 1.3.11.

### Changed

- Scrolling costs less. Chrome tried `:has()` on every `div` of the page for selectors such as
  `card div:has(> button)`; the theme now finds the inner element and steps up, which gives the same elements.
  Over a scroll through Home, Liked Songs and an album the theme's script time went from 115-131 to 71 ms on
  Vantagraph and from 86 to 64 ms on Vantagraph Custom (warmed up session).

## [5.1.5](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.1.5) - 2026-11-29

Spotify 1.3.11 and a lighter class mapper. Checked on Spotify `1.3.11.2657` with Spicetify `2.46.7`: panels,
player bar, hearts and 37 pages look the same as on 1.3.10.

### Changed

- The theme does less work while Spotify redraws. Names Spicetify gives by itself are no longer queried, an added
  piece of the page is probed once before the ~220 selectors run on it, the `:has()` pass over the document runs at
  most once every 250 ms, and the check for names Spicetify takes over runs with that pass instead of every frame.
  Over the same scroll through Home, Liked Songs and an album, the theme's script time went from 167 to 98 ms
  right after launch (67 ms on a second pass). Idle cost stays at about 10 ms per 20 seconds.

## [5.1.4](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.1.4) - 2026-11-22

Spotify 1.3.10 and a faster class mapper. Checked on Spotify `1.3.10.2586` with Spicetify `2.46.7`: panels, player
bar, top bar, hearts and 37 pages look the same as on 1.3.9.

### Changed

- Scrolling is lighter. For every node Spotify adds, the theme walked all its ancestors with `closest()` to try
  some 40 `:has()` selectors; over a scroll through Home, Liked Songs and an album that cost about 1.8 s of CPU and
  the longest frame on Home was 146 ms. One document pass per idle period now finds the same elements: the theme's
  own script time over the same scroll is about 50 ms, and the longest frame on Liked Songs went from 133 to 36 ms.

### Fixed

- Album and playlist headers showed every separator twice (`Artist • • 2005 • • 18 songs`). Spotify 1.3.10 writes
  the separator as text and Spicetify gives that span a legacy name whose old rule draws a second one.

## [5.1.3](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.1.3) - 2026-11-13

Spotify 1.3.9 and Spicetify 2.46.7. Spicetify 2.46.7 maps many more legacy class names on Windows too (the
left sidebar, the search box, the library, the home filter chips, the top bar). The compatibility layer of 5.1.0
gave those same names to its own picks, so a name sat on two elements and every rule written against it ran twice.
Needs Spotify `1.3.3+` (tested on `1.3.9.2055`) and Spicetify `2.45.2+` (tested on `2.46.7`).

### Fixed

- The player bar: the progress row overlapped the controls with the default density, sat 18px under an empty band
  with Comfortable, and the controls hugged it with Compact. The progress row now keeps its own band at the top of
  the card, the density only sets the height of the controls zone under it (64, 72 or 90px), and the controls sit
  in the middle of that zone. The bar's layout follows Spotify's `data-testid` marks, so it no longer depends on
  which box Spicetify gives the legacy `main-nowPlayingBar-*` names to.
- Classes derived from a legacy name leave together with it, so the result is the same on every launch.
- The library was squeezed to 232px inside its 420px panel, the search box collapsed to its icon and the home
  filter chips (All, Music, Podcasts) were gone. An alias now gives a legacy name only while Spicetify does not:
  once an element carries the name natively, the alias drops it everywhere. The next css-map update is handled
  the same way.
- The saved-track colour in the player bar: Spotify 1.3.9 renamed the now playing widget to `now-playing-widget-v2`.

### Changed

- The top-right icons are 19px (Spotify draws 16px) with one 8px gap between all four; the left group follows.
- The top bar has one order: back, forward and Marketplace in the same 32px buttons and 8px gaps as the right
  group, and Lyric Miniplayer always before Vantagraph Settings (they swapped places between launches).

## [5.1.2](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.1.2) - 2026-10-30

macOS consistency for Spotify 1.3.6 and Spicetify 2.46. Spicetify 2.46 maps 153 legacy class names only on macOS builds
of Spotify: cards, the track list, the entity header, the top bar, home shortcuts, the progress bars and the playlist page.
Windows builds do not get them, so on a Mac the theme's rules written against those names reached other elements than on
Windows: boxes shifted and the top bar sat crooked. Needs Spotify `1.3.3+` (tested on `1.3.6.1921`) and Spicetify `2.45.2+`
(tested on `2.46.4`). The macOS path was checked on Windows with the macOS names emulated.

### Fixed

- macOS: a new `MAC` section in `theme.js` lists those names. On a Mac the alias layer gives them as `vg-mac--<name>`, and the
  theme's own selectors (class map, aliases, `user.css`, the styles `theme.js` injects, the Marketplace copy of `user.css`) read
  that twin, so every rule reaches the same elements as on Windows. Spotify's own stylesheets are left alone.
- The Now Playing panel is found again on Spotify 1.3.6, which dropped its `NowPlayingView` class.

### Added

- `src/utils/qa/qa-mac.js` checks the macOS path rule by rule, and `src/utils/qa/diag-console.js` prints versions, platform,
  panel geometry and where each legacy name comes from, for reports from other machines.

## [5.1.1](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.1.1) - 2026-10-12

Spotify 1.3.4 support. Spotify 1.3.4 removed more class names, this time from the player bar, the root grid and the top bar. Same
method as the last release: the elements are found again through markup Spotify keeps. Needs Spotify `1.3.3+` (tested on
`1.3.4.258`) and Spicetify `2.45.2+`.

### Fixed

- The player bar lost its layout. Spotify fixes its box at 72px, so the progress row pushed the controls against the bottom edge.
  The bar has its height back, with the progress row on top and the controls centred.
- The three panel areas (`Root__main-view`, `Root__right-sidebar`, `Root__now-playing-bar`) were no longer found because the root grid
  lost its class name. They are found from the left sidebar's position now.
- The top bar buttons of the theme (Vantagraph Settings, Lyric Miniplayer) were not added at all, because Spicetify looks for two boxes by
  class names Spotify removed.
- The fill of the progress and volume bars fell back to Spotify's light colour.
- Shuffle, previous, next and repeat sat higher than play, and the progress row left a gap under them. All six controls share one
  centre line now.
- The left panel was painted 2px shorter than the main view, and the main view carried a 5px inset of its own inside its box. Left,
  main and right share the same top and bottom edge.

### Changed

- The player bar is a card inset like the panels: the same 8px from both window edges. The gap above and below the panels equals
  the gap between them (8px, 10px with Comfortable density).

## [5.1.0](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.1.0) - 2026-10-05

Spotify 1.3.3 support. Spotify re-hashed its class names and Spicetify's `css-map` does not know the new ones yet, so every rule
written against a name such as `main-card-card` or `Root__main-view` stopped reaching any element. Needs Spotify `1.3.3+` and
Spicetify `2.45.2+`. For Spotify 1.3.1 and older use the [outdated build](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.0.3-outdated).

### Added

- A compatibility layer in `theme.js`. 62 legacy class names and the three panel areas are given to the markup Spotify ships now, found through
  `data-testid`, roles, encore ids, structure and grid areas, so cards, shelves, track rows, the entity header, the player bar and
  the three panels are styled again. When Spicetify maps the names again both routes land on the same elements.
- Volume+ settings open from a right-click on the `%` button and from the quick volume panel. Spicetify menu items no longer
  show up in Spotify 1.3.3, so the profile menu entry alone left the window out of reach.
- The lyric miniplayer settings open in a Spotify modal. Spotify 1.3.3 answers `window.open` with `null`, so the separate window
  never appeared.
- A QA harness in `src/utils/qa/` that drives a real Spotify: pages, panels, every setting, the extensions, panel alignment and
  heart colours.

### Changed

- Home cards hide their play button with `visibility` instead of opacity alone, which keeps about 90 layers out of the
  compositor. Scrolling Home went from 73 to 136-182 fps in the test.
- The density setting, with and without a background image, keeps the left panel, the main view and the right panel on the same
  top and bottom edges.
- The lyrics highlight follows the accent colour through Spotify's lyrics colour variables.

### Fixed

- The liked heart was not red in the six light palettes: the light-theme icon rule outweighed the heart rule.
- Removing the background image left the Glass palette on. The palette that was active before comes back.
- The "Vantagraph Settings" link in the lyric miniplayer settings did nothing.
- The global search icon was not replaced by the custom one.
- The play icon over a background image, and the settings tab row collapsing while groups were open (both were on `main` after 5.0.3).
- The 60px glow behind the header artwork, the "next track" card and the card hover now behave as designed again.

## [5.0.3](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.0.3) - 2026-09-24

### Changed

- The wave bars next to the progress bar animate in CSS on the compositor instead of being redrawn from JavaScript. The main
  thread while music plays went from 58-81% busy to 14-22%.
- The custom icon set replaced 139 `:has()` rules, re-evaluated for every mounted list row, with one rule per icon. Liked Songs
  scrolls at 142-158 fps.
- The class mapper only processes the parts of the page that changed.
- State icons (play and pause, heart, shuffle, home) switch instantly.

### Fixed

- 10 snippets repaired for Spotify 1.3: Friend Activity, What's New, Shuffle, Ads Banner, New Release Promo Card, Home Shortcuts
  Grid, Mood / Time Recommendations, Thin Library Rows, Spacing Visualizer and the Encore Audit report.
- Custom icons whose original glyph stayed visible, and stale icons left on buttons Spotify reuses.
- Icons already on screen at startup are replaced right away.
- A request per track to Spotify's retired audio-analysis endpoint, which always failed, is gone.

### Security

- Font name, font URL and accent colour are validated before they reach CSS or a `<link>` (code scanning alert #2).
- The Volume+ settings popup no longer puts stored values through the HTML parser (code scanning alert #1).

## [5.0.2](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.0.2) - 2026-08-21

### Fixed

- The theme did nothing when installed from the Spicetify Marketplace. The
  manifest listed `theme.js` in `include` as a relative path, and the
  Marketplace uses those entries verbatim as script sources, resolved against
  Spotify's own document. The request 404'd, the engine never ran, and without
  it there are no `vg-*` classes and no colour bridge, so a Marketplace install
  left the client untouched. The entries are absolute URLs now. Manual installs
  were never affected, which is why this went unnoticed since the first release.

### Added

- Every extension now ships with the Marketplace install. Previously only the
  theme was listed, so a Marketplace user got no settings panel, no icon set,
  no lyric miniplayer, no taskbar player, no volume wheel and no loop tool.

### Changed

- New Marketplace preview image. The old one was a full 1376x768 screenshot at
  1.4 MB, which reads as a smudge in a grid of theme cards.
- `docs/INSTALL.md` opens by separating the Marketplace path from the manual
  one. It used to claim the files were already in place after a Marketplace
  install and send the reader to a section full of commands they cannot run.
- README rebuilt around the Spicetify Marketplace, which renders it inside
  Spotify. All image and document links are absolute, because the Marketplace
  does not rewrite relative links and a reader inside Spotify would otherwise
  click into nothing.
- The long-form content moved out of the README into `docs/`: installation,
  the eleven themes, the settings panel and the extensions each have their own
  page now.
- README published in five languages: English, Turkish, Spanish, Chinese and
  Russian.
- Screenshots renamed to kebab-case and `manifest.json` updated in step, so the
  Marketplace preview keeps resolving.

### Fixed

- `LICENSE` is now the verbatim AGPL-3.0 text, with the supplemental
  attribution terms in `NOTICE`. GitHub previously reported the licence as
  "Other" because the addendum sat above the licence text.
- Three broken navigation anchors in `README_TR.md` and `README_ES.md`. They
  pointed at headings whose anchors differ because GitHub keeps the invisible
  variation selector that follows an emoji.

---

## [5.0.1](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.0.1) - 2026-07-05

A maintenance release. No palette, icon or extension API changes, so it is a
safe drop-in over 5.0.0.

### Added

- **Next Track widget toggle.** The "up next" card above the progress bar can
  be hidden, under Settings, Snippets, Hide Buttons. Shown by default and
  persisted like every other snippet.

### Fixed

- **The like icon reflects the real state again.** Recent Spotify builds stopped
  changing the button's `aria-label` between liked and unliked, which left the
  heart permanently coloured whatever the track's actual state. It now keys off
  `aria-checked`, so it lights up only when the track really is saved.

---

## [5.0.0](https://github.com/Miabeyefendi/Vantagraph/releases/tag/5.0.0) - 2026-06-14

First public release.

### Added

- **Eleven palettes**, five dark and six light, each tuned for long listening
  sessions rather than for a screenshot.
- **An in-app settings panel.** A five-tab modal inside Spotify: theme, font,
  layout, background, snippets. Every control applies live.
- **A custom icon set.** 66 hand-drawn SVGs replacing Spotify's Encore icons
  across the topbar, sidebar, player and context menus.
- **Lyric Miniplayer.** A picture-in-picture window with word-synced karaoke,
  translations, a vinyl display and eight animation presets.
- **Taskbar Player.** A borderless, always-on-top bar on
  `documentPictureInPicture` that keeps working while another application is
  fullscreen.
- **Volume+.** Scroll wheel volume on the bar, middle-click mute, a percentage
  tooltip, quick presets and a mute-state visual.
- **LoopyLoop.** Right-click the progress bar to set start and end points.
  Loops persist per track in localStorage.
- **Thirty-plus snippets.** Hide friend activity, the ads banner, "Made for
  You", "Top Mixes" and the podcasts filter. Rounded images, a modern
  scrollbar, thin library rows, auto-hide sidebar, and a set of developer tools
  covering a layout grid, element highlighter, spacing visualiser, CSS variable
  monitor and DOM mutation logger.
- **Custom backgrounds.** Any image URL, or the current album cover, with live
  blur, brightness, contrast and saturation sliders.
- **Custom font and accent.** Any Google Font or a local one, any HEX accent.
- **One-click reset** that wipes every `vantagraph:*` key, injected style, body
  class and inline variable.

---

[Unreleased]: https://github.com/Miabeyefendi/Vantagraph/compare/5.1.8...HEAD
[5.1.8]: https://github.com/Miabeyefendi/Vantagraph/compare/5.1.7...5.1.8
[5.1.7]: https://github.com/Miabeyefendi/Vantagraph/compare/5.1.6...5.1.7
[5.1.6]: https://github.com/Miabeyefendi/Vantagraph/compare/5.1.5...5.1.6
[5.1.5]: https://github.com/Miabeyefendi/Vantagraph/compare/5.1.4...5.1.5
[5.1.4]: https://github.com/Miabeyefendi/Vantagraph/compare/5.1.3...5.1.4
[5.1.3]: https://github.com/Miabeyefendi/Vantagraph/compare/5.1.2...5.1.3
[5.1.2]: https://github.com/Miabeyefendi/Vantagraph/compare/5.1.1...5.1.2
[5.1.1]: https://github.com/Miabeyefendi/Vantagraph/compare/5.1.0...5.1.1
[5.1.0]: https://github.com/Miabeyefendi/Vantagraph/compare/5.0.3...5.1.0
[5.0.3]: https://github.com/Miabeyefendi/Vantagraph/compare/5.0.2...5.0.3
[5.0.2]: https://github.com/Miabeyefendi/Vantagraph/compare/5.0.1...5.0.2
