# Lab 20 - Reflected XSS in canonical link tag

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | Contexts - link tag |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/context/lab-canonical-link-tag |

---

## 🎯 Objective
Input lands in a `<link rel=canonical>` tag - trigger `alert` from there.

## 🐞 The vulnerability — what it was and why it worked
My input is reflected into the `href` of a `<link rel="canonical">` in the head. I can't open a new tag, but I **can add attributes** to the existing `<link>`. Adding an `accesskey` plus an `onclick` lets the victim fire my JS with a keyboard shortcut (ALT+SHIFT+key).

## 🧠 Methodology / thought process
1. Found my input inside the canonical `<link href="...">`.
2. Tag injection is limited, but attribute injection works.
3. Added `accesskey='x'` plus `onclick` so a key combo fires it.
4. Reported the ALT+SHIFT+X trigger as delivery.

## 💥 Payload(s) used and why they bypass the filter
```
?'accesskey='x'onclick='alert(1)
```
**Why it works / bypasses the filter:** Breaking out of the href value lets me add `accesskey='x'` and `onclick='alert(1)'` to the `<link>`. The access-key combo 'clicks' the element and runs the handler - firing XSS from a normally non-interactive tag.

## 🛡️ Mitigation
Encode user input placed into tag attributes; never reflect it into `<link>` hrefs.

## 🔑 Takeaway
`accesskey` can turn a non-clickable tag into an XSS trigger.
