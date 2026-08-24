# Lab 09 - Reflected DOM XSS

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | DOM - reflected |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-reflected |

---

## 🎯 Objective
Trigger `alert` via a reflected value that reaches `eval()`.

## 🐞 The vulnerability — what it was and why it worked
The search feature returns a JSON response, and the page's JavaScript runs that response through **`eval()`**. My search term ends up inside a JSON string that gets eval'd, so if I break out of the string and the surrounding object, I can inject raw JavaScript that executes.

## 🧠 Methodology / thought process
1. Saw the search term echoed inside a JSON blob that client JS passes to `eval()`.
2. Understood that `eval` executes text as code, so breaking the JSON string = code execution.
3. Crafted input to close the string and the object, then add my call.

## 💥 Payload(s) used and why they bypass the filter
```
\"-alert(1)}//
```
**Why it works / bypasses the filter:** The `\"` closes the JSON string, `-alert(1)` is valid JS that runs while keeping the expression syntactically OK, `}` closes the object, and `//` comments out the leftover so `eval` doesn't error.

## 🛡️ Mitigation
Never `eval()` a server response. Use `JSON.parse`, which reads data without executing it.

## 🔑 Takeaway
A reflected value reaching a client-side `eval` sink is game over.
