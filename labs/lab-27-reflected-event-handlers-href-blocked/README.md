# Lab 27 - Reflected XSS with event handlers and href attributes blocked

| | |
|---|---|
| **Difficulty** | 🟥 Expert |
| **Category** | Contexts - filter |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-event-handlers-and-href-attributes-blocked |

---

## 🎯 Objective
Make `alert` run on click when both event handlers (`on*`) and `href` are blocked.

## 🐞 The vulnerability — what it was and why it worked
The filter strips every `on*` event handler and the `href` attribute, killing the usual vectors. The bypass uses SVG's `<animate>` element, which can **write a value into another element's attribute over time**. I use it to set an anchor's `href` to a `javascript:` URL indirectly, sidestepping the static `href` block.

## 🧠 Methodology / thought process
1. Confirmed `on*` handlers and `href` are both filtered out.
2. Recalled SVG `<animate>` can set attributes (including href) dynamically.
3. Used `<animate attributeName=href values=javascript:alert(1)>` inside an anchor.
4. The user clicks the visible text to trigger it.

## 💥 Payload(s) used and why they bypass the filter
```
<svg><a><animate attributeName=href values=javascript:alert(1) /><text x=20 y=20>Click me</text></a></svg>
```
**Why it works / bypasses the filter:** `<animate>` writes `javascript:alert(1)` into the anchor's `href` at runtime, so the static filter that blocks a literal `href` attribute never sees it. Clicking the `<text>` follows the now-animated javascript href and runs the code.

## 🛡️ Mitigation
Sanitise SVG; disallow animated writes to `href`; enforce a strict CSP.

## 🔑 Takeaway
SVG `<animate>` can set `href` even when `href`/`on*` are filtered.
