# Lab 08 - DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | DOM - AngularJS |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-angularjs-expression |

---

## 🎯 Objective
Trigger `alert` even though `<`, `>` and `"` are encoded.

## 🐞 The vulnerability — what it was and why it worked
The page runs **AngularJS** (look for `ng-app`). Angular scans the page for `{{ }}` expressions and evaluates them as code. Because the exploit lives inside Angular's own template syntax, I don't need any HTML tags or quotes - so the fact that `<`, `>`, `"` are HTML-encoded doesn't stop me at all.

## 🧠 Methodology / thought process
1. Spotted `ng-app` in the HTML - a big signal that Angular template injection is possible.
2. Knew that with Angular I can skip HTML tags entirely and use `{{expression}}`.
3. Used a known gadget that reaches JS's `constructor` to run arbitrary code.

## 💥 Payload(s) used and why they bypass the filter
```
{{$on.constructor('alert(1)')()}}
```
**Why it works / bypasses the filter:** Angular evaluates the `{{...}}` expression. `$on.constructor` is the `Function` constructor, so `constructor('alert(1)')()` builds and calls a function running `alert(1)` - all without `<`, `>` or `"`, which is exactly what the filter encodes.

## 🛡️ Mitigation
Don't reflect user input inside Angular-bound regions. Keep untrusted data out of template scopes.

## 🔑 Takeaway
Framework template injection walks straight past HTML encoding.
