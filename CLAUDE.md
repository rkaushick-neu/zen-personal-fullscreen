# Personal full screen

A CSS-only Zen Browser mod that restyles the full screen and pointer lock popups. Sibling of Personal URL bar. No JavaScript, dependencies or build step.

## Files

- `chrome.css`: the mod, hand-written.
- `preferences.json`: the settings. Dropdowns are string prefs; defaults are unset and shown as placeholders.
- `theme.json`, `readme.md`: store metadata and readme. Bump `version` when releasing.
- `preview.html`: dev only. Run `python3 -m http.server`, open `/preview.html`. It loads the real `chrome.css` and swaps each `-moz-pref()` for an always-true or always-false media query. Its base rules and icons are stand-ins for Firefox's.

## How it works

- Both popups are HTML popovers with the class `.pointerlockfswarning`. Markup, CSS and logic are Firefox's: `fullscreen-and-pointerlock.inc.xhtml`, `fullscreen-and-pointerlock.css`, and `PointerlockFsWarning` in `browser-fullScreenAndPointerLock.js`.
- States: `[onscreen]` on entering, `[ontop]` when the pointer touches the top edge, neither while hiding. They only set `--pfs-y` and `--pfs-opacity`.
- `::before` is Firefox's lock or warning icon. `::after` is the lights.
- The exit button's short label is its `::after`, chosen by `data-l10n-id`, English only. The browser's text is at `font-size: 0`, so if `::after` is ever blocked the button looks empty: remove the short label then.
- Colors follow `--zen-primary-color` and `zen.view.window.scheme`. All lengths follow `--pfs-size`.

## Constraints

- Mods load as user styles, so overriding any browser rule needs `!important`.
- The popup is removed on `transitionend`. A transition must always run on hiding: never `transition: none` or 0s, and give all properties one duration.
- Never hide or fake the domain or icon. Keep "not secure" distinct.
- Text contrast is at least 4.5:1 over pure white and pure black video, without blur. `--pfs-max` and `--pfs-min` ensure it for each transparency; measure again if they, the text colors or the button's tints change.
- Keep the popup near the top: the hover logic assumes it.
- Keep `pointer-events: none` on the popup and lights.
- Old store limits: name 25 characters, description 100, a 600x400 PNG, about 65,000 characters in total. The theme-store repo is archived.

## Compatibility

- Built against Zen 1.28b (Firefox 162.0.2), macOS. The popup's code is the same in 1.26b.
- zen-browser/desktop PR #16605 would lock the popup's colors, font, motion and `::after`. It is a security protection: adapt to it, don't work around it.
