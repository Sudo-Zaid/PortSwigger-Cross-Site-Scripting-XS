# Lab 25 - Reflected XSS with AngularJS sandbox escape without strings

| | |
|---|---|
| **Difficulty** | 🟥 Expert |
| **Category** | Contexts - AngularJS sandbox |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-without-strings |

---

## 🎯 Objective
Escape the old AngularJS sandbox and run `alert` - without using any string literals.

## 🐞 The vulnerability — what it was and why it worked
Old AngularJS versions had a 'sandbox' meant to stop expressions reaching dangerous JS. It was famously breakable. Here it's harder: string literals are also filtered, so I can't just write `'alert(1)'`. The escape uses Angular gadgets - overriding `charAt` and using the `orderBy` filter with `String.fromCharCode` - to build my code from character codes instead of a string.

## 🧠 Methodology / thought process
1. Confirmed AngularJS is present and expressions evaluate.
2. Direct sandbox-escape payloads with strings were filtered.
3. Used a known gadget chain that avoids literal strings by overriding `charAt` and generating text via `fromCharCode`.
4. Fed the generated code through `orderBy` so Angular executes it.

## 💥 Payload(s) used and why they bypass the filter
```
search=1&toString().constructor.prototype.charAt%3d[].join;[1]|orderBy:toString().constructor.fromCharCode(120,61,97,108,101,114,116,40,49,41)=1
```
**Why it works / bypasses the filter:** Overriding `charAt` with `[].join` breaks the sandbox's string checks, and `fromCharCode(...)` builds `x=alert(1)` from numbers - no string literal appears. `orderBy` then evaluates it, so the sandbox is escaped without any of the filtered characters.

## 🛡️ Mitigation
Stop using vulnerable AngularJS 1.x, and never reflect user input into Angular templates.

## 🔑 Takeaway
Angular 1.x sandboxes are breakable; even 'no strings' is beatable with `fromCharCode`.
