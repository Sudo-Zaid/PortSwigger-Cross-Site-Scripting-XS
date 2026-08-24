# Lab 02 - Stored XSS into HTML context with nothing encoded

| | |
|---|---|
| **Difficulty** | 🟩 Apprentice |
| **Category** | Stored - HTML body |
| **PortSwigger** | https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded |

---

## 🎯 Objective
Post a blog comment that runs `alert` for every future visitor.

## 🐞 The vulnerability — what it was and why it worked
The comment I post is **saved in the database** and then printed into the blog page's HTML with no encoding. Unlike reflected XSS, I don't need to trick a victim into clicking a link - my script is stored and fires automatically for anyone who opens the post, including the admin.

## 🧠 Methodology / thought process
1. Posted a comment with a marker to see where comments appear.
2. Checked the page source and found my comment text placed raw inside the HTML body.
3. Confirmed there's no encoding, so I re-posted with a script tag as the comment.

## 💥 Payload(s) used and why they bypass the filter
```
<script>alert(1)</script>
```
**Why it works / bypasses the filter:** The stored comment is served back verbatim inside HTML body context, so the browser runs it for every viewer - no filter stands in the way.

## 🛡️ Mitigation
HTML-entity encode stored content when rendering it. Validate/normalise on input as a second layer.

## 🔑 Takeaway
Stored XSS fires for everyone automatically - much higher impact than reflected.
