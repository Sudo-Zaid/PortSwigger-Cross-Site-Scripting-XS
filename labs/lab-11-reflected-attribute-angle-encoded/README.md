# Lab 11 - Reflected XSS into attribute with angle brackets HTML-encoded

| | |
|---|---|
| **Difficulty** | 🟩 Apprentice |
| **Category** | Contexts - attribute |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded |

---

## 🎯 Objective
Run `alert` when my input lands inside a quoted HTML attribute, with `<` and `>` encoded.

## 🐞 The vulnerability — what it was and why it worked
My input is reflected inside a quoted attribute, e.g. `<input value="HERE">`. The app encodes `<` and `>`, so I **cannot open a new tag**. But it does NOT encode the double quote - so I can close the attribute and add a brand-new event-handler attribute to the existing tag instead.

## 🧠 Methodology / thought process
1. Found my input inside `value="..."` of a search field.
2. Tested `<` - it came back encoded (`&lt;`), so tag injection is dead.
3. Tested `"` - it survived, meaning I can break out of the attribute and add my own attributes.
4. Chose an auto-firing event so no click is needed.

## 💥 Payload(s) used and why they bypass the filter
```
" autofocus onfocus=alert(1) x="
```
**Why it works / bypasses the filter:** The first `"` closes the original `value` attribute. `autofocus` makes the field grab focus on load, and `onfocus=alert(1)` fires the moment it does. The trailing `x="` swallows the leftover quote so the tag stays valid. No angle brackets are used, so the `<`/`>` encoding is irrelevant.

## 🛡️ Mitigation
Attribute-encode output too - encode quotes (`"` -> `&quot;`), not just angle brackets. Avoid reflecting input into attributes.

## 🔑 Takeaway
When `<>` are blocked, don't open a tag - break the attribute and add an event.
