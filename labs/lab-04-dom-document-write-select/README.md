# Lab 04 - DOM XSS in document.write sink inside a select element

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | DOM - document.write |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element |

---

## 🎯 Objective
Get `alert` to run via the stock-checker dropdown.

## 🐞 The vulnerability — what it was and why it worked
Same dangerous sink as Lab 03 (`document.write`), but this time my input is written **inside a `<select>` dropdown**. Browsers are picky inside `<select>` - my injected tags won't run until I first **close the select element**. So the extra step here is escaping the select context before injecting.

## 🧠 Methodology / thought process
1. Saw that the `storeId` parameter is written by JS into `<option>` items inside a `<select>`.
2. Tried a normal `<img onerror>` - it did nothing, because it sat inside `<select>` where it isn't rendered.
3. Concluded I must close `</select>` first, then inject my element.

## 💥 Payload(s) used and why they bypass the filter
```
"></select><img src=1 onerror=alert(1)>
```
**Why it works / bypasses the filter:** `">` closes the current option/attribute, `</select>` escapes the dropdown context so the browser will actually render what follows, and `<img src=1 onerror=alert(1)>` then fires because its `src` fails to load.

## 🛡️ Mitigation
Don't build markup from untrusted input with `document.write`. Render options through safe templating.

## 🔑 Takeaway
The sink is the same; the trick is escaping the surrounding `<select>` first.
