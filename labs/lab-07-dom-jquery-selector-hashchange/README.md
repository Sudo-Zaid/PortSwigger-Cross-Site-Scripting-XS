# Lab 07 - DOM XSS in jQuery selector sink using a hashchange event

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | DOM - jQuery selector |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event |

---

## 🎯 Objective
Deliver an exploit to the victim that calls `print()`.

## 🐞 The vulnerability — what it was and why it worked
The page listens for the `hashchange` event and passes `location.hash` into a jQuery `$()` selector. If the hash contains an HTML string, jQuery **builds that HTML into a real element** instead of selecting one. So I can make jQuery create an `<img>` with an `onerror`. To trigger it on the victim, I host an iframe that changes its own hash after loading.

## 🧠 Methodology / thought process
1. Saw JS doing `$(location.hash)` inside a `hashchange` handler.
2. Knew jQuery `$('<html>')` creates elements, so a hash of `<img onerror>` would build and fire.
3. Needed a delivery method - used an iframe whose `onload` appends the payload to the hash, forcing a hashchange.

## 💥 Payload(s) used and why they bypass the filter
```
<iframe src="https://LAB-ID.web-security-academy.net/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>
```
**Why it works / bypasses the filter:** Loading the iframe then appending to `src` changes the hash -> fires `hashchange` -> jQuery turns the hash HTML into an `<img>` whose `onerror` runs `print()`. The victim triggers it just by loading the page.

## 🛡️ Mitigation
Never pass `location.hash` to a jQuery selector. Treat it as data, not as a selector or HTML.

## 🔑 Takeaway
jQuery `$()` builds HTML from strings - a source in the hash reaches an execution sink.
