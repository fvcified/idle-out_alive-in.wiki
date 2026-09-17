<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Features</h1>
<h2>Visibility Overrides (experimental)</h2>
<p>Overrides DOM properties that pages use to check whether they are visible:</p>

Property | Overridden value
-- | --
document.visibilityState | always "visible"
document.hidden | always false


<p>Marked experimental because overriding these properties can break sites that legitimately rely on them (for example, pausing video/audio, or reducing background work).</p>
<h2>Event Blocking</h2>
<p>Globally prevents these events from firing or being listened to on the page:</p>
<ul>
<li><code>blur</code></li>
<li><code>focus</code></li>
<li><code>visibilitychange</code></li>
<li><code>mouseleave</code></li>
<li><code>mouseout</code></li>
<li><code>lostpointercapture</code></li>
</ul>
<p>This is the main mechanism that stops sites from detecting a tab switch or focus loss.</p>
<h2>Redirect Blocking</h2>
<p>Blocks JavaScript initiated navigation while the page is hidden, using the Navigation API. Automatically disabled (and grayed out in Options) on browsers that don't support the Navigation API.</p>
<h2>General</h2>
<ul>
<li><strong>Display logs</strong>: prints extension activity to the browser console, for debugging only</li>
<li><strong>Open FAQs page on updates</strong>: automatically opens the wiki FAQ page after the extension updates</li>
</ul>
<h2>Per hostname behavior</h2>
<p>All of the above only apply on hostnames you've explicitly enabled, see <a href="https://claude.ai/chat/Usage">Usage</a>. You can also fine tune behavior per hostname with <a href="https://claude.ai/chat/Policies">Policies</a>.</p></body></html><!--EndFragment-->
</body>
</html># Features

## Visibility Overrides (experimental)

Overrides DOM properties that pages use to check whether they are visible:

| Property | Overridden value |
|---|---|
| `document.visibilityState` | always `"visible"` |
| `document.hidden` | always `false` |

Marked experimental because overriding these properties can break sites that legitimately rely on them (for example, pausing video/audio, or reducing background work).

## Event Blocking

Globally prevents these events from firing or being listened to on the page:

- `blur`
- `focus`
- `visibilitychange`
- `mouseleave`
- `mouseout`
- `lostpointercapture`

This is the main mechanism that stops sites from detecting a tab switch or focus loss.

## Redirect Blocking

Blocks JavaScript initiated navigation while the page is hidden, using the Navigation API. Automatically disabled (and grayed out in Options) on browsers that don't support the Navigation API.

## General

- **Display logs**: prints extension activity to the browser console, for debugging only
- **Open FAQs page on updates**: automatically opens the wiki FAQ page after the extension updates

## Per hostname behavior

All of the above only apply on hostnames you've explicitly enabled, see [[Usage](https://claude.ai/chat/Usage)](Usage). You can also fine tune behavior per hostname with [[Policies](https://claude.ai/chat/Policies)](Policies).