# Lab 24 - Reflected XSS into a template literal with brackets, quotes, backslash & backticks Unicode-escaped

| | |
|---|---|
| **Difficulty** | 🟧 Practitioner |
| **Category** | Contexts - template literal |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/contexts/lab-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped |

---

## 🎯 Objective
Run `alert` when input sits inside a JavaScript template literal (backticks).

## 🐞 The vulnerability — what it was and why it worked
My input is inside a **template literal** - a backtick string like `` `...HERE...` ``. Angle brackets, quotes, backslash and even backticks are escaped, so I can't close the string. But template literals have a built-in feature: anything inside `${ }` is **evaluated as JavaScript**. I don't need to break out at all - I just use the expression syntax.

## 🧠 Methodology / thought process
1. Spotted my input inside a backtick-delimited template literal.
2. Every breakout character is escaped - closing the string is impossible.
3. Remembered `${...}` runs code inside template literals, no breakout needed.
4. Dropped my call straight into an expression.

## 💥 Payload(s) used and why they bypass the filter
```
${alert(1)}
```
**Why it works / bypasses the filter:** Template literals evaluate `${expression}` as live JavaScript. `${alert(1)}` runs directly - no quote, tag, or backtick is needed, so the escaping of all those characters is irrelevant.

## 🛡️ Mitigation
Never place untrusted data inside template literals; JS-encode it or use safe interpolation that treats it as data.

## 🔑 Takeaway
In a template literal, `${...}` executes code with zero breakout.
