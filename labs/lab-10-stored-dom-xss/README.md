# Lab 10 - Stored DOM XSS

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | DOM - stored |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-stored |

---

## 🎯 Objective
Post a comment that runs `alert` via a client-side HTML sink.

## 🐞 The vulnerability — what it was and why it worked
Comments are **stored** on the server, then rendered on the client with jQuery's `.html()` (which is `innerHTML` under the hood). The client-side sanitisation strips a few things but still lets an `<img onerror>` through. So it's stored XSS whose execution happens in the browser DOM - a stored + DOM combination.

## 🧠 Methodology / thought process
1. Posted a marker comment and watched how it's inserted - via `.html()` on the client.
2. Tried a script tag (blocked by innerHTML rules) then an image vector.
3. The `<img onerror>` survived the weak client-side filter and fired.

## 💥 Payload(s) used and why they bypass the filter
```
<img src=1 onerror=alert(1)>
```
**Why it works / bypasses the filter:** `.html()` inserts the comment as real HTML; the broken `src` triggers `onerror`. The client filter doesn't strip `img`/`onerror`, so it bypasses the sanitisation for every viewer.

## 🛡️ Mitigation
Sanitise stored content with DOMPurify before inserting via `innerHTML`; prefer `textContent`.

## 🔑 Takeaway
Stored data reaching a client HTML sink = stored DOM XSS.
