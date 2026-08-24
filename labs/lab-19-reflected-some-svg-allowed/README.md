# Lab 19 - Reflected XSS with some SVG markup allowed

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | Contexts - SVG |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed |

---

## 🎯 Objective
The WAF blocks common vectors but allows some SVG - use it to call `alert`.

## 🐞 The vulnerability — what it was and why it worked
The filter allows a small set of SVG elements/events while blocking the popular ones (`svg onload`, `img onerror`). SVG has its **own animation tags and events** that filters often forget. Enumerating them shows `<animatetransform>` with `onbegin` gets through.

## 🧠 Methodology / thought process
1. Tested `<svg onload>` and `<img onerror>` - both blocked.
2. Fuzzed SVG-specific tags with Intruder - `<animatetransform>` survived.
3. Fuzzed SVG events - `onbegin` (fires when animation starts) survived.
4. Combined the two allowed pieces.

## 💥 Payload(s) used and why they bypass the filter
```
<svg><animatetransform onbegin=alert(1)>
```
**Why it works / bypasses the filter:** `<svg>` and `<animatetransform>` are in the allowed subset, and `onbegin` fires automatically when the animation begins. The filter blocked the famous SVG vectors but missed the animation tag/event pair.

## 🛡️ Mitigation
Whitelist a strict, minimal set of safe SVG (or sanitise with DOMPurify's SVG profile) and add CSP.

## 🔑 Takeaway
SVG animation tags/events are an extra attack surface filters miss.
