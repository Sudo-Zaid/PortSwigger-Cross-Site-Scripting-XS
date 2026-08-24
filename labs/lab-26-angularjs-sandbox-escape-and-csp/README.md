# Lab 26 - Reflected XSS with AngularJS sandbox escape and CSP

| | |
|---|---|
| **Difficulty** | 🟥 Expert |
| **Category** | Contexts - AngularJS + CSP |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp |

---

## 🎯 Objective
Escape the Angular sandbox AND get past a CSP to run `alert`.

## 🐞 The vulnerability — what it was and why it worked
Two defences at once: the AngularJS sandbox and a Content Security Policy. But the CSP **allows Angular itself to run**, and Angular can execute expressions - so if I run my code *through* Angular, the CSP sees legitimate framework activity, not a blocked inline script. I use an `ng-focus` event on an input plus a gadget to escape the sandbox.

## 🧠 Methodology / thought process
1. Noted Angular is present and the CSP permits Angular's own scripts.
2. Direct inline script is blocked by CSP, so I must execute via Angular.
3. Used an `ng-focus` handler with a sandbox-escape gadget.
4. Auto-focused the element with a `#id` fragment to trigger it.

## 💥 Payload(s) used and why they bypass the filter
```
?search=<input id=x ng-focus=$event.composedPath()|orderBy:'(z=alert)(document.cookie)'>#x
```
**Why it works / bypasses the filter:** Angular processes `ng-focus`; the `$event.composedPath()|orderBy:'...'` gadget escapes the sandbox and runs `alert(document.cookie)`. Because execution happens through Angular (which the CSP whitelists), the policy isn't violated - CSP + sandbox both bypassed.

## 🛡️ Mitigation
Remove Angular from user-controlled regions and use a strict nonce-based CSP that doesn't allow framework eval.

## 🔑 Takeaway
If CSP trusts your framework, run your payload through the framework.
