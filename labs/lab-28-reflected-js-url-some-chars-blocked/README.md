# Lab 28 - Reflected XSS in a JavaScript URL with some characters blocked

| | |
|---|---|
| **Difficulty** | 🟥 Expert |
| **Category** | Contexts - JS URL |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-url-some-characters-blocked |

---

## 🎯 Objective
Run `alert(document.cookie)` from inside a `javascript:` URL where parentheses and some characters are blocked.

## 🐞 The vulnerability — what it was and why it worked
My input is reflected into a `javascript:` URL that the page uses, and it must also keep a surrounding JSON structure valid. Parentheses are blocked, so I can't call `alert(...)` directly. The bypass assigns `alert` to `window.onerror` and then `throw`s a value - when an uncaught value is thrown, the browser calls `onerror` with it, effectively calling `alert` **without using parentheses**.

## 🧠 Methodology / thought process
1. Found input reflected into a `javascript:` URL wrapped in JSON.
2. Parentheses filtered, so direct function calls are out.
3. Used the `onerror = alert; throw ...` trick to call alert without parens.
4. Kept the surrounding JSON syntactically valid with comments and object padding.

## 💥 Payload(s) used and why they bypass the filter
```
https://LAB-ID.web-security-academy.net/post?postId=5&'},x=x=>{throw/**/onerror=alert,1337},toString=x,window+'',{x:'
```
**Why it works / bypasses the filter:** `onerror=alert` makes the global error handler point to `alert`; `throw 1337` raises an uncaught value, so the browser invokes `onerror(1337)` = `alert(1337)` - no parentheses used. The `{...}` padding and `/**/` comment keep the JSON/JS around it valid so nothing errors first.

## 🛡️ Mitigation
Encode data placed into URLs; never build `javascript:` URLs from user input.

## 🔑 Takeaway
No-parentheses alert: `onerror=alert` + `throw`.
