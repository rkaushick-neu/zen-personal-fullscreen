# Personal full screen

A clean, modern look for the popup that says "youtube.com is now full screen". It matches your workspace's color and pairs with [Personal URL bar](https://github.com/rkaushick-neu/zen-personal-url-bar).

![The full screen popup in slate blue, with string lights along its bottom edge](https://raw.githubusercontent.com/rkaushick-neu/zen-personal-fullscreen/main/assets/hero.png)

The popup that appears when a site takes control of your pointer gets the same look.

![The popup in six workspace colors, in dark mode on the left and light mode on the right](https://raw.githubusercontent.com/rkaushick-neu/zen-personal-fullscreen/main/assets/colors.png)

## Settings

- **Color**: Match workspace (default), Dark or Light.
- **Transparency**: 0% to 40%. The default is 20%.
- **Size**: Small, Medium (default) or Large.
- **String lights**: twinkling lights along the bottom edge. Off by default.
- **Hide the exit button**: Esc still works. Off by default.

![The settings: Dark and Light colors, Small and Large sizes, string lights, and the exit button hidden](https://raw.githubusercontent.com/rkaushick-neu/zen-personal-fullscreen/main/assets/options.png)

The site's name and the lock or warning icon always stay visible, because they tell you which site took over your screen.

## Is it safe?

You don't have to take my word for it. The whole mod is one short, readable file, [`chrome.css`](chrome.css).

- **No code**: it's only CSS, with no JavaScript. It can't read your passwords, history or files.
- **No connections**: it loads nothing from the internet and collects nothing.
- **Nothing important hidden**: the site's name and the lock or warning icon always stay visible.

To check, search `chrome.css` for `url(`, `@import` and `http`. Every match is on one line: the string lights, a drawing embedded in the file. The `http://www.w3.org/2000/svg` in it is a standard label for SVG images, not a link that gets opened, and each `url(%23...)` points to a color inside the drawing.

## Install

1. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. In `about:support`, open your profile folder. Add the contents of `chrome.css` to `chrome/userChrome.css` there, creating the folder and file if needed.
3. Restart Zen.

By hand, there is no settings page. Create these in `about:config` instead:

| Setting | Type | Values |
|---|---|---|
| `mod.personalfullscreen.color` | String | `dark` or `light` |
| `mod.personalfullscreen.transparency` | String | `0`, `10`, `30` or `40` |
| `mod.personalfullscreen.size` | String | `small` or `large` |
| `mod.personalfullscreen.lights` | Boolean | `true` |
| `mod.personalfullscreen.hidebutton` | Boolean | `true` |

Delete a setting to go back to its default.

## Notes

- How long the popup stays is up to Zen, not this mod. In `about:config`, change `full-screen-api.warning.timeout` (milliseconds, 3000 by default). Pages that capture the keyboard use `full-screen-api.keyboardlock-warning.timeout`, and the pointer popup uses `pointer-lock-api.warning.timeout`.
- The exit button says "Exit (esc)" in English. Other languages keep Zen's own text.
- With Reduce Motion turned on in your system settings, the popup only fades and the lights stop twinkling.
- Made for Zen 1.28b on macOS. A later Zen version may limit how much mods can change this popup.

## Credits and license

The panel and lights come from [Personal URL bar](https://github.com/rkaushick-neu/zen-personal-url-bar), which is based on [Cleaned URL bar](https://github.com/dinnoyow/zen-cleaned-url-bar) by DinnoDEV. MIT licensed, see `LICENSE`.
