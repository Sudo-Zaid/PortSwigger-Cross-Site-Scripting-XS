# Lab 22 - Reflected XSS into a JS string with angle brackets & double quotes HTML-encoded and single quotes escaped

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | Contexts - JS string |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-double-quotes-encoded-single-quotes-escaped |

---

## 🎯 Objective
Break out of a JS string when `<>` and `"` are encoded and `'` is backslash-escaped.

## 🐞 The vulnerability — what it was and why it worked
My input is inside a JS string. Angle brackets and double quotes are HTML-encoded (so no tag/quote breakout), and the single quote is escaped as `'`. The mistake: the app **doesn't stop me sending my own backslash**. I send a backslash right before their added one, which turns their escaping backslash into a harmless literal - leaving my quote unescaped.

## 🧠 Methodology / thought process
1. Confirmed input is inside a single-quoted JS string.
2. Saw `'` comes back as `'` (escaped) - normal breakout blocked.
3. Sent a leading backslash to 'escape their escape'.
4. This freed my quote to close the string, then injected JS.

## 💥 Payload(s) used and why they bypass the filter
```
\'-alert(1)//
```
**Why it works / bypasses the filter:** My `\` + their auto-added `\` before my `'` becomes `\` = one literal backslash, so my following `'` is NOT escaped and closes the string. `-alert(1)` runs, and `//` comments out the rest. Classic 'escape-the-escape'.

## 🛡️ Mitigation
JS-encode ALL metacharacters, including backslash, using a context-aware encoder. Don't hand-roll escaping.

## 🔑 Takeaway
A backslash defeats naive quote-escaping: escape-the-escape.
