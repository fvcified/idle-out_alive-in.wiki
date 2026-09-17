# Policies

Policies let you unblock specific events on specific hostnames, without turning the extension off entirely on that site.

This is useful when a site breaks because it legitimately needs one of the blocked events, for example a site that needs to detect `blur` to auto-save a form.

## Format

A JSON object where each key is a hostname and the value is an array of event names to exclude from blocking:

```json
{
  "docs.google.com": ["blur"],
  "example.com": ["blur", "focus"]
}
```

## Supported event names

- `blur`
- `focus`
- `visibility` (maps to the `visibilitychange` event)
- `mouseleave`
- `mouseout`
- `pointercapture` (maps to the `lostpointercapture` event)

## Where to set it

Options page, **Policies** section. Paste your JSON and click **Save Options**. Invalid JSON shows an error and is not saved.