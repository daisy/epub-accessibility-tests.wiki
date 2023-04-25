This guide to document authoring conventions for test books.

_Anyone creating new test content should start by copying an existing test book to save time._

# Markup
## Document format

The test books are EPUB3 files and should pass inspection by both EPUBCheck and Ace, except of course, if they have a flaw that is related to the test itself.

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

Use language consistent with that of the existing fundamental test books. 
