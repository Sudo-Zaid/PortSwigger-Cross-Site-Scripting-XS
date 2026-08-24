# Lab 23 - Stored XSS into onclick event with quotes/backslash escaped

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | Contexts - event attribute |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-onclick-event-angle-brackets-double-quotes-html-encoded-single-quotes-backslash-escaped |

---

## 🎯 Objective
Store a value that runs `alert` from inside an `onclick` handler despite heavy escaping.

## 🐞 The vulnerability — what it was and why it worked
My input lands inside an `onclick="..."` attribute. Angle brackets, double quotes, single quotes and backslashes are all filtered/escaped at the JS level. The trick: an **HTML entity** like `&apos;` is decoded by the HTML parser back into a real quote *before* the JavaScript in the event handler runs - so I smuggle a quote past the JS escaping using its HTML-entity form.

## 🧠 Methodology / thought process
1. Found input inside an inline `onclick` handler with strong JS escaping.
2. Direct quotes are escaped, so I need a quote the JS layer won't see coming.
3. Recalled that event-handler attributes are HTML-decoded first, so `&apos;` becomes `'`.
4. Used the entity form of the quote to break the JS string.

## 💥 Payload(s) used and why they bypass the filter
```
http://foo?&apos;-alert(1)-&apos;
```
**Why it works / bypasses the filter:** The HTML parser decodes `&apos;` into a real `'` inside the `onclick` attribute *before* the JS engine reads it. That revived quote breaks out of the string, so `-alert(1)-` runs. The JS-level escaping never saw a literal quote to escape.

## 🛡️ Mitigation
Encode consistently across BOTH the HTML and JS layers; avoid putting user data in inline event handlers.

## 🔑 Takeaway
HTML entities get decoded inside event attributes - they can revive quotes.
