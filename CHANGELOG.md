# Changelog

## Unreleased

### Features
- **`compare_power`** (off by default): when the remote and the media player disagree on the power, the status is *States differ* and the full view tells what each says. In YAML and in the visual editor, for both cards.

## 1.5.0 - 2027-01-01

### Features
- **`animations: false`**: stops everything that moves in one card, its animations and its transitions, and keeps its states and its buttons. In YAML and in the visual editor, for the full card and the mini card. Nothing changes without it, and the reduced motion setting of the system still stops them everywhere.

### Performance
- The JavaScript files of the release are minified: they are about a quarter smaller, so dashboards download and read them faster. Nothing else changes.

## 1.4.1 - 2026-12-27

### Fixes
- With the classic header (`illustration: false`), a page scrolled to its end no longer moves up when the card is drawn again.

## 1.4.0 - 2026-12-23

### Features
- **Denon AVR Plus** (custom integration, `denonavr_plus`): Denon and Marantz receivers set up with it are detected, and the D-pad, OK, back and menu go through its `denonavr_plus.send_command` action, whether its remote entity is enabled or not (#26).

### Fixes
- `integration: denonavr` on a Denon AVR Plus receiver no longer fails with "Action denonavr.get_command not found": the card uses the integration the receiver is set up with (#26).

## 1.3.0 - 2026-12-23

### Features
- AV receivers: **Denon and Marantz** (`denonavr`) and **Yamaha** (`yamaha`) are detected like the TVs. The D-pad, OK and back drive the receiver's on-screen menu, and menu opens the setup menu on Denon and Marantz; volume, mute, sources and transport go through the media player (#26).
- The header draws a receiver under the TV, with its own icon, for these two integrations and for any other media player used alone whose device class is *receiver*.

## 1.2.6 - 2026-12-10

### Fixes
- Translations: a card built before its language had loaded (masonry view, a cached view, a cold start of the Home Assistant app) now switches to its language once the file is in, instead of staying in English; a language file that fails to load is fetched again a few times; the language picked in Home Assistant is fetched at once too. The visual editor's labels and options follow as well.
- Buttons follow the ha-* charter: the keys, OK and the app buttons have a slightly stronger outline on a see-through face (the app buttons lose their tinted face and get rounder), an accent face and outline on hover, and the active one an accent outline.

## 1.2.5 - 2026-12-10

### Fixes
- Status pill: placed again whenever the card's width changes, even by a fraction of a pixel. The width was rounded, so a card crossing a CSS breakpoint by a quarter of a pixel kept the old placement, the title cut beside the label.
- Status pill: a label cut by less than a pixel under the subtitle is now seen — the pill's whole width may pass the line's by 0.05 px at most, not half a pixel, before it keeps its dot alone.

## 1.2.4 - 2026-11-27

### Fixes
- Idle states use the theme's secondary text colour (`--secondary-text-color`), like every ha-* card.

## 1.2.3 - 2026-11-24

### Maintenance
- The card source is split into ES modules: `src/` (entry `src/index.js`), cut at its sections, with the translations in one file per language (`i18n/<lang>.js`). `scripts/bundle.mjs` concatenates them back, in their original order, into the same single file and per-language files as before; the tests evaluate that bundle.

## 1.2.2 - 2026-11-22

### Performance
- Card picker: the previews are back (`preview: true`), and light. Each card's preview is drawn only once it scrolls into view of Home Assistant's card picker, which otherwise builds the preview of every card at once: until then it holds Home Assistant's state (no render, no history request, no animation). On a dashboard or in the card editor the card is drawn as before.

## 1.2.1 - 2026-11-22

### Performance
- Card picker: the cards no longer ask Home Assistant for a live preview (`preview: false` in `window.customCards`). The picker drew every card at once (history requests, animations), which made the list slow to open; it now shows each card's description instead.

## 1.2.0 - 2026-11-20

### Features
- The header's round icon carries the brand logo of the integration (Apple TV, Android TV, Philips, Samsung, LG webOS, Roku, Fire TV, Freebox, Kodi) as an 18 px white badge at its bottom right, in the full and the mini card.
- The status pill sits at the right of the header, on the title's line (under the subtitle when the title would be cut, as before).
- Without `entity`, the card takes the first TV remote (as the visual editor proposes) instead of showing an error.

### Fixes
- Illustrated header: the picture takes less of the width (44 % of the card, at most 220 px), so the title is less often cut at around 400 px.
- With swipe gestures, a press on the D-pad cancelled by the browser (`pointercancel`) or still held when the card leaves the page no longer sends the key under the finger.

### Performance
- The media player (or remote) of the same device is found from an index of the entity registry built once per registry change, instead of walking the whole registry on every state change of the instance.

### Maintenance
- The commitlint config is an ES module (the package is `"type": "module"`): the local `commit-msg` hook no longer crashes.

## 1.1.1 - 2026-11-18

### Fixes
- Illustrated header: `auto` now follows the Home Assistant theme alone — a light theme keeps the day picture after sunset, a dark theme still shows the night one.

## 1.1.0 - 2026-11-17

### Features
- Illustrated header on both cards (90 px): a living-room wall with the title on the left, the TV on its stand with the integration's box (Apple TV, SHIELD, Chromecast, Fire TV, Roku, Freebox Player, Kodi box) and its remote standing on a shelf strip running edge to edge; Philips TVs glow with Ambilight. The screen tells the state: dark with a red standby light when off, the home screen when on, the artwork (or a panning picture) with its progress while playing, a pause sign when paused. The header icon's colour follows the state (blue on, grey off, amber buffering, red unavailable).
- Day and night pictures night after sunset (`sun.sun`) or with the dark theme, forced with `illustration_theme: day | night`; `illustration: false` keeps the classic header. Both options are in the visual editors, translated in the 22 languages; animations honour `prefers-reduced-motion`.
- **Status pill** right after the title on both cards (illustration on and off): a dot and the state (Playing, Paused, On, Off, Buffering, Unavailable…) in the colour of the header icon; the subtitle no longer repeats the state. It stays beside the title only while the whole title and the pill's whole label fit on that row (measured in the real fonts, so in every language); otherwise it takes its own line under a one-line subtitle, and keeps only its dot when even that would not fit above the ground strip or on a card of 200 px or less.
- The header's power and expand / collapse buttons are 24 px frosted rounds on one line in the top right corner (the detail button last), on the banner and on the classic header, instead of larger buttons in the middle of the header.

### Fixes
- Night picture with the dark theme even while the sun is up (`illustration_theme: auto`): the header is night when `sun.sun` is below the horizon or Home Assistant's theme is dark; `day` / `night` still force it.

## 1.0.0 - 2026-11-14

### Features
- **Remote Card** (`custom:remote-card`): a TV and streaming box remote with a header showing the device name, what is playing (app · title, dancing bars while it plays, progress bar) and the power key (outlined in the accent color while on); a large round D-pad with OK; back, home and menu; a volume rocker with mute and a channel rocker when the TV has channels; play / pause, previous and next; a popup at the top of the card with app shortcuts (`apps`: a source, an Android TV activity, a remote command or any action) and the player's sources.
- **Remote Mini Card** (`custom:remote-mini-card`): power, what is playing (artwork, title, progress), play / pause and volume, with a detail button that unfolds the full remote and folds back on a click elsewhere.
- Integrations: **Apple TV**, **Android TV Remote**, **Philips TV**, **Samsung Smart TV**, **LG webOS TV**, **Roku**, **Android Debug Bridge** (Fire TV), **Freebox Player** (custom `freebox_player`, no entity) and **Kodi**, detected from the platform of the remote or the player of the same device; any other media player gets its media keys. `commands` remaps or hides any key (YAML only).
- Long press repeats the direction, volume and channel keys, keys are sent on the press, optional swipe gestures on the D-pad, haptic feedback; keys the TV or its player does not support are hidden.
- Visual editor for both cards, Sections view sizes, narrow layouts, light and dark themes, `prefers-reduced-motion`, keyboard navigation, 22 languages (English in the bundle, the others loaded on demand).
