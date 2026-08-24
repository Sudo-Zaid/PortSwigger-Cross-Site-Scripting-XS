# Lab 06 - DOM XSS in jQuery anchor href sink using location.search

| | |
|---|---|
| **Difficulty** | 🟩 Apprentice |
| **Category** | DOM - jQuery href |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink |

---

## 🎯 Objective
Make the 'Back' link run `alert` using the `returnPath` parameter.

## 🐞 The vulnerability — what it was and why it worked
jQuery reads the `returnPath` value from the URL and sets it as the `href` of the back-link using `.attr('href', returnPath)`. A link `href` is a **URL sink** - if I put a `javascript:` URL there, it runs when the link is clicked. The app trusts my input as a safe URL, which it isn't.

## 🧠 Methodology / thought process
1. Noticed the back-link's `href` mirrors the `returnPath` query parameter.
2. Recognised a URL/href sink - the classic move is the `javascript:` scheme.
3. Set `returnPath` to a javascript URL and clicked the link.

## 💥 Payload(s) used and why they bypass the filter
```
?returnPath=javascript:alert(document.cookie)
```
**Why it works / bypasses the filter:** A `javascript:` URL in an `href` executes as code when followed. The sink never checks the scheme, so `http/https` isn't enforced and my JS runs.

## 🛡️ Mitigation
Whitelist URL schemes (only allow `http`/`https`) before assigning anything to an `href`. Reject `javascript:`.

## 🔑 Takeaway
Any href/URL sink accepts the `javascript:` scheme - always test it.
