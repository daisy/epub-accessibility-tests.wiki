This guide is aimed at documenting our existing conventions, both for markup and terminology, used in our test EPUBs in this repository.

Anyone creating new test content should start by copying an existing test book to save time.

# Markup
## Document format

The EPUBs should be version 3.0 or 3.0.1. They should pass inspection by both epubcheck and Ace, except of course, if they have a flaw that is related to the test itself.

## Tests

Each test goes in an HTML file. Tests are to be structured like this:

```
<section id="TEST_ID">
<h2><span class="test-title">Short title</span> (<span class="test-id">TEST_ID</span>)</h2>
<p class="desc">A short description of the test, which will appear on the webform generated from this book.</p>

... additional markup related to this test...
</section>
```

## Table of Contents

Each test gets an entry in the table of contents. Include both its title and its ID. E.g.

```
<li><a href="file.xhtml#TEST_ID">Test title (TEST_ID)</a></li>
```

# Terminology

_Section under development_

Reading App

Assistive Technology or AT

Match the terms in specifications where applicable. E.g. "fallback" instead of "fall back".
