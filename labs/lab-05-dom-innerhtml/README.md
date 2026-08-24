# Lab 05 - DOM XSS in innerHTML sink using source location.search

| | |
|---|---|
| **Difficulty** | 🟩 Apprentice |
| **Category** | DOM - innerHTML |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink |

---

## 🎯 Objective
Trigger `alert` through the search JavaScript.

## 🐞 The vulnerability — what it was and why it worked
Client-side JS takes the search term from `location.search` and drops it into an element using `innerHTML`. Important detail: **`innerHTML` will parse HTML but it will NOT run a `<script>` tag** inserted this way. So a plain script tag fails - I need a vector that executes without needing script tags: an image with a broken `src` that fires `onerror`.

## 🧠 Methodology / thought process
1. Found my search term being inserted via `element.innerHTML = searchTerm`.
2. Tried `<script>` - nothing happened (innerHTML never executes injected scripts).
3. Switched to an event-handler vector that runs on its own.

## 💥 Payload(s) used and why they bypass the filter
```
<img src=1 onerror=alert(1)>
```
**Why it works / bypasses the filter:** `innerHTML` renders the `<img>` element; the `src=1` is not a valid image so the browser triggers the `onerror` handler, which runs `alert(1)`. No `<script>` needed.

## 🛡️ Mitigation
Use `textContent` instead of `innerHTML`. If HTML is required, sanitise with DOMPurify.

## 🔑 Takeaway
Golden rule: `innerHTML` won't run `<script>` - use `onerror`/`onload` handlers instead.
