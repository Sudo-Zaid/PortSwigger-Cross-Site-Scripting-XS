# Lab 18 - Reflected XSS into HTML context with all tags blocked except custom ones

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | Contexts - custom tags |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-all-standard-tags-blocked |

---

## 🎯 Objective
All standard HTML tags are blocked - use a custom element to run `alert` on the victim.

## 🐞 The vulnerability — what it was and why it worked
The filter blocks every **standard** tag (`img`, `svg`, `script`, ...). But it can't blacklist tags that don't exist in the spec, so a made-up tag like `<xss>` slips through. Custom elements can still hold an event handler, and I auto-fire it with the fragment technique.

## 🧠 Methodology / thought process
1. Confirmed standard tags are stripped, but custom `<xss>` survives.
2. Custom tags can still carry `onfocus` + `tabindex`.
3. Used the `#id` fragment to auto-focus and fire without a click.
4. Delivered via a redirect to the crafted URL.

## 💥 Payload(s) used and why they bypass the filter
```
<script>location='https://LAB-ID.web-security-academy.net/?search=%3Cxss+id%3Dx+onfocus%3Dalert%28document.cookie%29%20tabindex=1%3E#x'</script>
```
**Why it works / bypasses the filter:** `<xss>` is a custom element, so a standard-tag blacklist can't catch it. `tabindex=1` makes it focusable and `#x` auto-focuses it, firing `onfocus`. The filter only knew about real tags, so an invented one walks past it.

## 🛡️ Mitigation
Blacklisting standard tags misses custom elements. Encode output and add CSP instead.

## 🔑 Takeaway
Custom elements dodge standard-tag blacklists.
