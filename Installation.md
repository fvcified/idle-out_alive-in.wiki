# Installation

There is currently no store listing, so the extension must be loaded manually (unpacked).

## Chrome / Edge / Whale / other Chromium browsers

1. Download or clone this repository
2. `npm install`
3. `npm run build` (compiles the source into a `dist/` folder)
4. Open `chrome://extensions` (or `edge://extensions`)
5. Turn on **Developer mode** (top right corner)
6. Click **Load unpacked**
7. Select the `dist/` folder inside the repo, not the repo root

## Firefox

1. Download or clone this repository
2. `npm install`
3. `npm run build:firefox` (compiles the source into a `dist-firefox/` folder)
4. Open `about:debugging#/runtime/this-firefox`
5. Click **Load Temporary Add-on**
6. Select any file inside the `dist-firefox/` folder

> **Note:** Firefox only supports temporary add-ons for unsigned extensions. The extension will be unloaded when Firefox is closed. To use it permanently, the extension must be signed. You can do this for free by submitting it to [Firefox Add-on Store (AMO)](https://addons.mozilla.org). Alternatively, you can disable signature enforcement in Firefox Nightly or Developer Edition via `about:config` -> `xpinstall.signatures.required` -> `false`.

## After installing

On first install, the Options page opens automatically. It stays closed by default afterward. You can always reopen it by right clicking the toolbar icon and choosing **Options**, or from the extensions management page.

See [Usage](https://github.com/fvcified/idle-out_alive-in/wiki/Usage) for how to actually enable the extension on a site.