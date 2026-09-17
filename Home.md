<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Idle Out, Alive In</h1>
<p>A Manifest V3 browser extension that prevents idle timeouts by simulating an active/visible tab, and blocks some events sites commonly use to detect when you switch tabs or lose focus.</p>
<p>The extension is <strong>OFF by default</strong> on every site. You choose which hostnames it runs on.</p>
<h2>Wiki Pages</h2>
<ul>
<li><a href="https://github.com/fvcified/idle-out_alive-in/wiki/Installation">Installation</a></li>
<li><a href="https://github.com/fvcified/idle-out_alive-in/wiki/Usage">Usage</a></li>
<li><a href="https://github.com/fvcified/idle-out_alive-in/wiki/Features">Features</a></li>
<li><a href="https://github.com/fvcified/idle-out_alive-in/wiki/Policies">Policies</a></li>
<li><a href="https://github.com/fvcified/idle-out_alive-in/wiki/FAQ">FAQ</a></li>
</ul>
<h2>Quick Overview</h2>

  |  
-- | --
Manifest version | 3
Default state | Off everywhere, opt-in per hostname
Permissions | storage, tabs, <all_urls> (host permission)


<h2>Credit</h2>
<p>Part of the technical approach (overriding visibility properties, blocking visibility related events, per hostname whitelisting) was inspired by <a href="https://webextension.org/listing/always-active.html">Always Active Window</a>.</p>
<h2>Note</h2>
<p>This is a personal experiment built for my own use, with no guarantee of full compatibility on every site. Feel free to fork the repository if you'd like to use or modify it.</p></body></html><!--EndFragment-->
</body>
</html># Idle Out, Alive In

A Manifest V3 browser extension that prevents idle timeouts by simulating an active/visible tab, and blocks some events sites commonly use to detect when you switch tabs or lose focus.

The extension is **OFF by default** on every site. You choose which hostnames it runs on.

## Wiki Pages

- [[Installation](https://claude.ai/chat/Installation)](Installation)
- [[Usage](https://claude.ai/chat/Usage)](Usage)
- [[Features](https://claude.ai/chat/Features)](Features)
- [[Policies](https://claude.ai/chat/Policies)](Policies)
- [[FAQ](https://claude.ai/chat/FAQ)](FAQ)

## Quick Overview

| | |
|---|---|
| Manifest version | 3 |
| Default state | Off everywhere, opt-in per hostname |
| Permissions | `storage`, `tabs`, `<all_urls>` (host permission) |

## Credit

Part of the technical approach (overriding visibility properties, blocking visibility related events, per hostname whitelisting) was inspired by [[Always Active Window](https://webextension.org/listing/always-active.html)](https://webextension.org/listing/always-active.html).

## Note

This is a personal experiment built for my own use, with no guarantee of full compatibility on every site. Feel free to fork the repository if you'd like to use or modify it.