# Lab 29 - Reflected XSS protected by very strict CSP, with dangling markup attack

| | |
|---|---|
| **Difficulty** | 🟥 Expert |
| **Category** | CSP - dangling markup |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack |

---

## 🎯 Objective
Change the victim's email even though a very strict CSP blocks all script execution.

## 🐞 The vulnerability — what it was and why it worked
The CSP is so strict that **no JavaScript can run at all** - so classic XSS is impossible. Instead I use a **dangling markup** attack: an unterminated HTML attribute that 'swallows' the page's HTML (including the hidden CSRF token) up to the next quote and leaks it to my server as part of a URL. With the token stolen, I submit the email change.

## 🧠 Methodology / thought process
1. Confirmed the CSP blocks every script vector - no JS will execute.
2. Shifted goal from running JS to stealing data with pure markup.
3. Injected an unterminated `href` that captures following HTML (the CSRF token) into a request to my server.
4. Used the leaked token to POST the email change (CSRF).

## 💥 Payload(s) used and why they bypass the filter
```
"><a href="https://COLLAB-ID?x=
```
**Why it works / bypasses the filter:** The unterminated `href` has no closing quote, so the browser keeps reading page HTML into the attribute value until it hits the next quote - dragging the CSRF token with it. When that resource loads, the token is sent to my Collaborator. No script runs, so the strict CSP is irrelevant.

## 🛡️ Mitigation
Fix the injection; add `base-uri` and form-action CSP directives; never place secrets (tokens) in markup an attacker can capture.

## 🔑 Takeaway
When CSP kills JavaScript, dangling markup can still steal data.
