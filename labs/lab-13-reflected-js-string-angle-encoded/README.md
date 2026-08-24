# Lab 13 - Reflected XSS into a JavaScript string with angle brackets HTML encoded

| | |
|---|---|
| **Difficulty** | 🟩 Apprentice |
| **Category** | Contexts - JS string |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded |

---

## 🎯 Objective
Break out of a JavaScript string and run `alert`.

## 🐞 The vulnerability — what it was and why it worked
My input is reflected **inside a quoted JS string** in a `<script>` block, like `var q = 'HERE';`. The app encodes `<` and `>` (so I can't inject a tag), but it does NOT escape the single quote. So I break the string with a quote and write valid JavaScript.

## 🧠 Methodology / thought process
1. Found my input inside `'...'` in an inline script.
2. Angle brackets are encoded, so closing the script tag with `</script>` is out.
3. The single quote survived - so I can end the string and inject JS directly.

## 💥 Payload(s) used and why they bypass the filter
```
'-alert(1)-'
```
**Why it works / bypasses the filter:** The first `'` closes the string. `-alert(1)-` is a valid arithmetic expression that runs `alert(1)` as a side effect, and the final `'` re-opens a string so the original line still parses without a syntax error.

## 🛡️ Mitigation
JS-encode any data placed inside scripts (escape quotes and backslashes), or pass values via a data attribute and read them with `textContent`.

## 🔑 Takeaway
In a JS string context, break the quote - not the tag.
