Hello, I'm Maxime EUZIERE, JS developer for EQCSS.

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

- EQCSS.load(), called automatically on DOM ready. Its role is to find all the EQCSS code present in the page, gather it and parse it in order to extract all the useful parts. It can also be called manually if new EQCSS sources are added to the page after page load.

- EQCSS.apply(), called automatically on DOM ready, and when the user interacts with the page. Its role is to test all the queries parsed by EQCSS.load() and apply their respective styles into the page if they are applicable. It's called after "resize" events by default, but it can also be called on events like click, text input (like at the end of the test page: https://github.com/eqcss/eqcss/blob/gh-pages/test.html), scroll, or even manually, as soon as the display needs to be updated.

---

### EQCSS.load()

EQCSS code can be written alongside regular CSS code. Its syntax ( @element (...) { ... } ) is custom enough to stay ignored by browsers when they parse CSS. Although, it's clean enough to be colored by syntax highlighters. Ex: http://codepen.io/tomhodgins/pen/yYVdBq

That's why we allow to write EQCSS code directly in &lt;style> blocks (for embedded style) and &lt;link rel=stylesheet href=...> links (for external CSS files).

If you want to keep your EQCSS code separated from regular CSS, you can also include it in a &lt;script type="text/eqcss"> block (for embedded style) or &lt;script type="text/eqcss" src=...> includes (for external files)

EQCSS.load() fetches these four types of elements in the page, and gather their content into a string: EQCSS.code

Embedded styles are read via innerHTML, external files are read via a synchronous AJAX request.

EQCSS.code is then cleaned by a bunch of RegExps that remove all the comments, trim extra spaces and put each query on a separate line.

Before (HTML):

    <style>
    /* Hi */
    @element ".comments" and (max-width: 400px){
      /* HERE IT IS */
      .comments { background: yellow; }
    }
    /* BYE */
    </style>
    <script type="text/eqcss">
    @element ".minmaxwidthpixels" and (min-width: 250px) and (max-width: 300px){
      .minmaxwidthpixels { background: yellow; }
    }
    </script>


After:

    EQCSS.code = 
    "@element ".comments" and (max-width: 400px){  .comments { background: yellow; }  }
    @element ".minmaxwidthpixels" and (min-width: 250px) and (max-width: 300px){ .minmaxwidthpixels{ background: yellow; } }"

Then, another bunch of RegExps parse these lines and separate the queries, selectors, conditions and styles.

    EQCSS.queries = [
      "@element ".comments" and (max-width: 400px){  .comments { background: yellow; }  }",
      "@element ".minmaxwidthpixels" and (min-width: 250px) and (max-width: 300px){ .minmaxwidthpixels { background: yellow; } }"
    ]

    EQCSS.selectors = [
      ".comments",
      ".minmaxwidthpixels"
    ]

    EQCSS.conditions = [
      [
        {
          measure: "max-width,
          value: "400px"
        }
      ],
      [
        {
          measure: "min-width",
          value: "250px"
        },
        {
          measure: "max-width",
          value: "300px"
        }
      ]
    ]

    EQCSS.styles= [
      ".comments { background: yellow; }",
      ".minmaxwidthpixels { background: yellow; }"
    ]

---

### EQCSS.apply()

todo

---

### Polyfills

todo