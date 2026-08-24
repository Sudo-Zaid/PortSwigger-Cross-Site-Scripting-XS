# Lab 21 - Reflected XSS into a JavaScript string with single quote and backslash escaped

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | Contexts - JS string |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-single-quote-backslash-escaped |

---

## 🎯 Objective
Break out of a JS string even though `'` and `\` are escaped.

## 🐞 The vulnerability — what it was and why it worked
My input sits inside a JS string, and the app escapes both the single quote and the backslash - so I can't close the string the normal way. But the input is inside a `<script>` block, and the **HTML parser runs before the JS parser**: it will close the script element the moment it sees `</script>`, no matter what's happening inside the string.

## 🧠 Methodology / thought process
1. Confirmed input is inside `'...'` in an inline script.
2. Tried quote breakout - blocked (quote and backslash both escaped).
3. Remembered HTML parsing beats JS string escaping: `</script>` ends the block early.
4. Closed the script and injected a fresh element after it.

## 💥 Payload(s) used and why they bypass the filter
```
</script><img src=1 onerror=alert(1)>
```
**Why it works / bypasses the filter:** The HTML parser sees `</script>` and closes the script element regardless of the JS-string escaping. Everything after it is parsed as normal HTML, so the `<img onerror>` executes. Quote/backslash escaping simply doesn't apply to the HTML-level `</script>`.

## 🛡️ Mitigation
Encode `</` sequences and JS-encode the string; never rely on quote-escaping alone inside inline scripts.

## 🔑 Takeaway
`</script>` escapes any inline-script string - HTML parsing wins.
