# Lab 12 - Stored XSS into anchor href attribute with double quotes HTML-encoded

| | |
|---|---|
| **Difficulty** | 🟩 Apprentice |
| **Category** | Contexts - href |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-href-attribute-double-quotes-html-encoded |

---

## 🎯 Objective
Store a value that runs `alert` when the comment author's name is clicked.

## 🐞 The vulnerability — what it was and why it worked
The 'website' field of my comment is placed into an anchor's `href` (`<a href="HERE">`). Double quotes are encoded, so I can't break out of the attribute - but I don't need to, because **my whole value becomes the URL**. A `javascript:` URL as the href runs when clicked.

## 🧠 Methodology / thought process
1. Posted a comment with a website value and saw it become the author link's `href`.
2. Quote is encoded, so breaking out is off the table.
3. Realised the value itself IS the href, so the `javascript:` scheme is enough.

## 💥 Payload(s) used and why they bypass the filter
```
javascript:alert(1)
```
**Why it works / bypasses the filter:** Because my input is used as the entire URL, no quote-breaking is required. The browser executes a `javascript:` href when the link is clicked - the double-quote encoding doesn't matter here.

## 🛡️ Mitigation
Whitelist URL schemes (only `http`/`https`) before rendering user-supplied links.

## 🔑 Takeaway
If your input becomes the whole href value, `javascript:` alone wins.
