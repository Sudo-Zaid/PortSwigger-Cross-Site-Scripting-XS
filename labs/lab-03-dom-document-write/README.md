# Lab 03 - DOM XSS in document.write sink using source location.search

| | |
|---|---|
| **Difficulty** | 🟩 Apprentice |
| **Category** | DOM - document.write |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink |

---

## 🎯 Objective
Trigger `alert` through the page's own JavaScript.

## 🐞 The vulnerability — what it was and why it worked
The server response looks safe, but a piece of **client-side JavaScript** reads the URL query string (`location.search`) and feeds it into `document.write()` to build an `<img>` tag. `document.write` writes live HTML, so if I break out of the image's `src` attribute I can inject a whole new element. The bug is in the browser JS, not the server - this is DOM-based XSS.

## 🧠 Methodology / thought process
1. Searched something and noticed my input reappearing inside an `<img src="...">` built by JavaScript.
2. Opened DevTools and traced the flow: `location.search` -> `document.write('<img src="'+query+'">')`.
3. Realised I need to close the `src="` attribute and the `img` tag, then add my own tag with an event handler.

## 💥 Payload(s) used and why they bypass the filter
```
"><svg onload=alert(1)>
```
**Why it works / bypasses the filter:** The `">` closes the original `img src` attribute and tag; then `<svg onload=alert(1)>` is written as a brand-new element whose `onload` runs immediately. `document.write` happily parses it as real HTML.

## 🛡️ Mitigation
Never pass untrusted input to `document.write`. Use safe DOM APIs like `textContent`, or sanitise with DOMPurify.

## 🔑 Takeaway
DOM XSS = source (`location.search`) flows to a dangerous sink (`document.write`) in JS.
