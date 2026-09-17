# Usage

The extension does nothing until you explicitly enable it on a hostname.

## Enable a single site

1. Open the site you want to enable
2. Click the toolbar icon
3. The hostname is added to your active list and the tab reloads automatically
4. The toolbar icon shows an **ON** badge while the extension is active on that tab

Click the icon again on the same site to disable it (also reloads the tab).

## Enable multiple sites at once

1. Open the Options page
2. Go to **Active Sites**
3. Type or paste hostnames separated by commas, wildcards are supported:
   ```
   example.com, *.example.com, app.work.com
   ```
4. Click **Save Options**

`*.example.com` matches `example.com` itself and any subdomain (`app.example.com`, `sub.app.example.com`, etc).

## Choosing which features are active

The Options page lets you toggle each feature independently, see [Features](https://github.com/fvcified/idle-out_alive-in/wiki/Features) for what each one does. Turning individual toggles off does not disable the extension on a site, it only narrows what it does there.

## Factory reset

The **Factory Reset** button on the Options page clears all stored preferences (feature toggles, active sites, policies). Requires a double click to confirm.