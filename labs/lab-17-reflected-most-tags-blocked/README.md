# Lab 17 - Reflected XSS into HTML context with most tags and attributes blocked

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | Contexts - filter/WAF |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-most-tags-and-attributes-blocked |

---

## 🎯 Objective
Bypass a WAF that blocks most tags/attributes and make the victim's browser call `print()`.

## 🐞 The vulnerability — what it was and why it worked
A Web Application Firewall blocks nearly every common tag and event handler. Guessing is hopeless, so the method is to **enumerate exactly which tag and which event survive**, then combine them. A custom `<xss>` tag plus the `onfocus` event get through, and I auto-fire it using the URL fragment.

## 🧠 Methodology / thought process
1. Fuzzed tags with Burp Intruder - only a few (incl. custom `<xss>`) weren't blocked.
2. Fuzzed event attributes on the surviving tag - `onfocus` got through.
3. `onfocus` needs focus, so I added `tabindex` and used `#id` in the URL to auto-focus.
4. Delivered it to the victim inside an iframe pointing at the crafted URL.

## 💥 Payload(s) used and why they bypass the filter
```
<iframe src="https://LAB-ID.web-security-academy.net/?search=%3Cxss+id%3Dx+onfocus%3Dprint()%20tabindex=1%3E#x"></iframe>
```
**Why it works / bypasses the filter:** `<xss>` and `onfocus` are the two things Intruder proved the WAF doesn't block. `tabindex=1` makes the custom tag focusable, and the `#x` fragment focuses element id `x`, firing `onfocus=print()`. The blacklist never anticipated a custom tag + focus combo.

## 🛡️ Mitigation
Don't rely on tag/attribute blacklists - they're always bypassable. Use context-aware encoding plus a strong CSP.

## 🔑 Takeaway
Against a WAF: brute-force the allowed tag+event, then auto-fire with `#id`.
