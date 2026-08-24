# Lab 30 - Reflected XSS protected by CSP, with CSP bypass

| | |
|---|---|
| **Difficulty** | 🟥 Expert |
| **Category** | CSP - bypass |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass |

---

## 🎯 Objective
Run `alert` even though a CSP is in place - by abusing a weakness in how the CSP is built.

## 🐞 The vulnerability — what it was and why it worked
The CSP is partly built from a **user-controllable parameter**. That's the whole flaw: if I can influence the policy string, I can weaken it. I inject `script-src-elem 'unsafe-inline'`, which re-enables inline scripts, and then my injected `<script>` runs normally.

## 🧠 Methodology / thought process
1. Noticed a request parameter is reflected into the CSP header itself.
2. Realised controlling part of the CSP means I can loosen it.
3. Injected a directive that allows inline scripts (`'unsafe-inline'`).
4. With inline scripts re-enabled, my `<script>` executed.

## 💥 Payload(s) used and why they bypass the filter
```
?token=;script-src-elem 'unsafe-inline'   →   <script>alert(1)</script>
```
**Why it works / bypasses the filter:** Adding `script-src-elem 'unsafe-inline'` to the attacker-controlled part of the CSP re-permits inline scripts, so the injected `<script>alert(1)</script>` runs. A policy you can edit provides no protection at all.

## 🛡️ Mitigation
Never construct a CSP from user input. Use a fixed, nonce-based policy defined server-side.

## 🔑 Takeaway
A user-controllable CSP is no CSP - inject `unsafe-inline`.
