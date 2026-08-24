# Lab 01 - Reflected XSS into HTML context with nothing encoded

| | |
|---|---|
| **Difficulty** | 🟩 Apprentice |
| **Category** | Reflected - HTML body |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded |

---

## 🎯 Objective
Make the search box reflect a payload that runs `alert`.

## 🐞 The vulnerability — what it was and why it worked
The search feature takes whatever you type and prints it straight back into the page's HTML, with **no encoding at all**. Because the browser can't tell the difference between the page's real HTML and my injected text, it treats my `<script>` as a real script and runs it. This is the purest form of XSS - there is no filter to bypass.

## 🧠 Methodology / thought process
1. Typed a harmless marker `zaidtest` into the search box and searched.
2. Viewed the page source and saw `zaidtest` sitting directly inside `<h1>0 search results for zaidtest</h1>` - raw, unencoded.
3. Since it's plain HTML body context with nothing filtered, I went straight for a full script tag.

## 💥 Payload(s) used and why they bypass the filter
```
<script>alert(1)</script>
```
**Why it works / bypasses the filter:** There is no filter and no encoding, so the browser parses `<script>` as a genuine element and executes `alert(1)`.

## 🛡️ Mitigation
HTML-entity encode the search term on output so `<` becomes `&lt;`. Better: use a templating engine that auto-escapes by default (React, Django, Razor).

## 🔑 Takeaway
Always test the search box first. No encoding = the easiest XSS that exists.
