# FAQ

### Why is nothing happening on my site?

> The extension is off everywhere by default. Click the toolbar icon on that site, or add its hostname in the Options page under Active Sites. See [Usage](https://github.com/fvcified/idle-out_alive-in/wiki/Usage).

### A site broke after I enabled the extension, what do I do?

> Some sites rely on the events this extension blocks (for example auto-saving on `blur`, or pausing media on `visibilitychange`). Use [Policies](https://github.com/fvcified/idle-out_alive-in/wiki/Policies) to unblock specific events only on that hostname, instead of disabling the extension entirely.

### What does the ON badge on the toolbar icon mean?

> It means the extension is currently active on the site open in that tab, meaning the hostname is in your active list.

### Do I need to reload the page after changing settings?

> Yes. Content scripts run at `document_start`, so changes only take effect on the next page load. Toggling a site via the toolbar icon reloads the tab automatically; changes from the Options page do not, reload manually.

### Why is "Block JS redirection when page is hidden" grayed out?

> It depends on the Navigation API, which is not available in every browser. When unsupported, the toggle is automatically disabled.

### Does this work on Firefox?

> Yes, Firefox is supported starting from version 128. See [Installation](https://github.com/fvcified/idle-out_alive-in/wiki/Installation) for how to load it manually. Note that Firefox only supports temporary add-ons for unsigned extensions, so the extension will be unloaded when Firefox is closed unless it is signed via [AMO](https://addons.mozilla.org).

### Is this affiliated with "Always Active Window"?

> No. Part of the technical approach was inspired by [Always Active Window](https://webextension.org/listing/always-active.html), but this is a separate, independent project.

### Can I use or modify this for my own extension?

> This project is a personal experiment built for my own use, with no guarantee of full compatibility on every site. If you'd like to use or modify it, feel free to fork the repository.