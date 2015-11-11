Hello, I'm Maxime, JS developer for EQCSS.

In parallel to this documentation, let me suggest you to see the source code of the project:

https://github.com/eqcss/eqcss/blob/gh-pages/EQCSS.js

---

### Introduction

You can find a lot of documentation aboyt EQCSS's history, usage and philosophy out there:
- http://eqcss.github.io/eqcss/
- http://eqcss.github.io/eqcss/test.html
- http://codepen.io/tomhodgins/post/element-queries-for-css

So I will focus on the technical part: how does it work?

---

### Needs

When we started this project, the requirements for EQCSS were:
- extend CSS with revolutionary selectors and meta-selectors
- define a great syntax for Element Queries (most of the proposals we could find online didn't suit us)
- standalone (no jQuery)
- light
- fast
- compatible with IE8

What a great challenge!

---

### Organization

After a lot of discussion and thinking, here's how we organized the project and algorithm:

We have a global object EQCSS containing 2 functions:

- EQCSS.load(), called automatically on DOM ready. Its role is to finds all the EQCSS code present in the page, gather it and parse it in order to extract all the useful parts. It can be called manually if new EQCSS sources are added to the page after load.

- EQCSS.apply(), called automatically on DOM ready, and when the user interacts with the page. Its role is to test all the queries parsed by EQCSS.load() and apply their style to the page if they are applicable. It's called after "resize" events by default, but it can also be called on events like click, text input (like at the end of the test page: https://github.com/eqcss/eqcss/blob/gh-pages/test.html), scroll, or even manually as soon as the display needs to be updated.

---

### EQCSS.load()

---

### EQCSS.apply()

---

### Polyfills



