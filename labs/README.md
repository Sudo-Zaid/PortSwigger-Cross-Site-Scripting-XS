# 🧪 PortSwigger Cross-Site Scripting — Complete Labs & Concepts

> A structured, hands-on walkthrough of the **entire PortSwigger Web Security Academy XSS path** — every concept explained and all **30 official labs** documented, each in its own folder with objective, context, payload, why-it-works, and remediation.

![Topic](https://img.shields.io/badge/Topic-Cross--Site%20Scripting-red)
![Labs](https://img.shields.io/badge/Labs-30-blue)
![Source](https://img.shields.io/badge/Source-PortSwigger%20Web%20Security%20Academy-orange)
![Level](https://img.shields.io/badge/Level-Apprentice%20%E2%86%92%20Expert-blueviolet)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 About this repository

My complete study log for the [PortSwigger XSS topic](https://portswigger.net/web-security/cross-site-scripting). Every concept and every lab lives in its own file, so you can read one idea at a time, revise before an interview, or use it as a field reference during a pentest.

Each lab write-up follows one template: **objective → context → payload → why it works → remediation → takeaway**.

> ⚠️ **Legal / ethical notice:** All techniques here are for **authorized testing and education only** — the PortSwigger lab environment, apps you own, or systems you have written permission to test. See [NOTICE.md](NOTICE.md).

---

## 🗺️ Learning path

Read the concepts top-to-bottom, then solve the labs by difficulty.

| Stage | Read | Then solve |
|---|---|---|
| 1 — Foundations | [What is XSS](concepts/01-what-is-xss.md) · [Reflected](concepts/02-reflected-xss.md) · [Stored](concepts/03-stored-xss.md) · [DOM](concepts/04-dom-based-xss.md) | Labs 01–13 (Apprentice/DOM) |
| 2 — Contexts | [Output contexts](concepts/05-xss-contexts.md) · [Payloads & sinks](concepts/06-payloads-and-sinks.md) | Labs 11–13, 20–24 |
| 3 — Impact | [Exploiting XSS](concepts/09-exploiting-xss-impact.md) | Labs 14–16 |
| 4 — Filters | [Filter & WAF bypass](concepts/08-filter-and-waf-bypass.md) | Labs 17–19, 27 |
| 5 — CSP & frameworks | [CSP](concepts/07-content-security-policy.md) | Labs 25–26, 28–30 |
| 6 — Defense | [Prevention](concepts/10-how-to-prevent-xss.md) | — |

See the repeatable **[methodology playbook](methodology/README.md)** and the **[XSS cheat sheet](cheatsheets/xss-cheat-sheet.md)**.

---

## 🧾 All 30 labs

| # | Difficulty | Lab |
|---|---|---|
| 01 | 🟩 Apprentice | [Reflected XSS into HTML context with nothing encoded](labs/lab-01-reflected-html-nothing-encoded/) |
| 02 | 🟩 Apprentice | [Stored XSS into HTML context with nothing encoded](labs/lab-02-stored-html-nothing-encoded/) |
| 03 | 🟩 Apprentice | [DOM XSS in document.write sink using source location.search](labs/lab-03-dom-document-write/) |
| 04 | 🟧 Practitioner | [DOM XSS in document.write sink inside a select element](labs/lab-04-dom-document-write-select/) |
| 05 | 🟩 Apprentice | [DOM XSS in innerHTML sink using source location.search](labs/lab-05-dom-innerhtml/) |
| 06 | 🟩 Apprentice | [DOM XSS in jQuery anchor href sink using location.search](labs/lab-06-dom-jquery-href/) |
| 07 | 🟧 Practitioner | [DOM XSS in jQuery selector sink using a hashchange event](labs/lab-07-dom-jquery-selector-hashchange/) |
| 08 | 🟧 Practitioner | [DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded](labs/lab-08-dom-angularjs-expression/) |
| 09 | 🟧 Practitioner | [Reflected DOM XSS](labs/lab-09-reflected-dom-xss/) |
| 10 | 🟧 Practitioner | [Stored DOM XSS](labs/lab-10-stored-dom-xss/) |
| 11 | 🟩 Apprentice | [Reflected XSS into attribute with angle brackets HTML-encoded](labs/lab-11-reflected-attribute-angle-encoded/) |
| 12 | 🟩 Apprentice | [Stored XSS into anchor href attribute with double quotes HTML-encoded](labs/lab-12-stored-href-double-quotes-encoded/) |
| 13 | 🟩 Apprentice | [Reflected XSS into a JavaScript string with angle brackets HTML encoded](labs/lab-13-reflected-js-string-angle-encoded/) |
| 14 | 🟧 Practitioner | [Exploiting cross-site scripting to steal cookies](labs/lab-14-exploiting-steal-cookies/) |
| 15 | 🟧 Practitioner | [Exploiting cross-site scripting to capture passwords](labs/lab-15-exploiting-capture-passwords/) |
| 16 | 🟧 Practitioner | [Exploiting XSS to perform CSRF](labs/lab-16-exploiting-perform-csrf/) |
| 17 | 🟧 Practitioner | [Reflected XSS into HTML context with most tags and attributes blocked](labs/lab-17-reflected-most-tags-blocked/) |
| 18 | 🟧 Practitioner | [Reflected XSS into HTML context with all tags blocked except custom ones](labs/lab-18-reflected-all-tags-blocked-except-custom/) |
| 19 | 🟧 Practitioner | [Reflected XSS with some SVG markup allowed](labs/lab-19-reflected-some-svg-allowed/) |
| 20 | 🟧 Practitioner | [Reflected XSS in canonical link tag](labs/lab-20-reflected-canonical-link-tag/) |
| 21 | 🟧 Practitioner | [Reflected XSS into a JavaScript string with single quote and backslash escaped](labs/lab-21-reflected-js-string-single-quote-backslash-escaped/) |
| 22 | 🟧 Practitioner | [Reflected XSS into a JS string with angle brackets and double quotes HTML-encoded and single quotes escaped](labs/lab-22-reflected-js-string-angle-double-encoded-single-escaped/) |
| 23 | 🟧 Practitioner | [Stored XSS into onclick event with quotes/backslash escaped](labs/lab-23-stored-onclick-event-escaped/) |
| 24 | 🟧 Practitioner | [Reflected XSS into a template literal with angle brackets, quotes, backslash and backticks Unicode-escaped](labs/lab-24-reflected-template-literal-unicode-escaped/) |
| 25 | 🟥 Expert | [Reflected XSS with AngularJS sandbox escape without strings](labs/lab-25-angularjs-sandbox-escape-without-strings/) |
| 26 | 🟥 Expert | [Reflected XSS with AngularJS sandbox escape and CSP](labs/lab-26-angularjs-sandbox-escape-and-csp/) |
| 27 | 🟥 Expert | [Reflected XSS with event handlers and href attributes blocked](labs/lab-27-reflected-event-handlers-href-blocked/) |
| 28 | 🟥 Expert | [Reflected XSS in a JavaScript URL with some characters blocked](labs/lab-28-reflected-js-url-some-chars-blocked/) |
| 29 | 🟥 Expert | [Reflected XSS protected by very strict CSP, with dangling markup attack](labs/lab-29-reflected-strict-csp-dangling-markup/) |
| 30 | 🟥 Expert | [Reflected XSS protected by CSP, with CSP bypass](labs/lab-30-reflected-csp-bypass/) |

---

## 📂 Structure
```
concepts/     10 theory files (reflected, stored, DOM, contexts, CSP, bypass, prevention)
labs/         30 lab write-ups, one folder each
cheatsheets/  quick payload reference
methodology/  repeatable testing playbook
assets/       screenshots (add your own proof-of-solve here)
```

## 🔧 How I use it
1. Read the matching concept.
2. Open the lab on PortSwigger, try it **myself first**.
3. Compare with the write-up; drop a screenshot of the "Solved" banner into `assets/`.

---

_Written by Muhammad Zaid ([Sudo-Zaid](https://github.com/Sudo-Zaid)). MIT licensed. Not affiliated with PortSwigger._
