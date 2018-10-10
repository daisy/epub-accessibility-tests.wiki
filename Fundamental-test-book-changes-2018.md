Please provide your recommendations for improving the text of the tests listed on this page.

## Test of accessible login creation interface 
https://github.com/daisy/epub-accessibility-tests/issues/25

Existing:

[REQUIRED]file-010
The device can be started independently and essential accessibility for starting and exiting applications is available.

Recommended:
If you are using a hardware device, it can be started independently and essential accessibility for starting and exiting applications is available.
If you are using reading app that requires you to create an online account for getting started then the complete getting started process should be accessible.

## Mouse and keyboard and gestures may be selected 

https://github.com/daisy/epub-accessibility-tests/issues/14

Resolution: Add an instruction to add a note if the tests fails with the selected input method but passes with some other input method. Regarding the result of the test, it will remain "not supported" in this case.
 
## Test for moving between chapters with a screen reader 
https://github.com/daisy/epub-accessibility-tests/issues/6
 
 Existing: not available (New test)

Recommended:


## Add some text with which to evaluate read aloud pauses 
https://github.com/daisy/epub-accessibility-tests/issues/5

Existing:

[REQUIRED]ReadAloud-510
Text to Speech handles punctuation and document structure appropriately.
When Read Aloud is activated, there should be slight pauses after headings, graphs, list items etc., rather than to read as if it is one continuous section of text.

Recommended: 
New text may not be added. In the Navigation Tests chapter, on page 6 the test book has sample text consisting of headings, paragraphs, figures, footnote etc.  
A link to this passage may be provided to test the pauses in the reading with TTS.  
 

## Add a cover image to the test book(s) 
https://github.com/daisy/epub-accessibility-tests/issues/8

Resolution: Add a cover image to manifest and add the same image with alt text to the first XHTML.

## Side loading:
https://github.com/daisy/epub-accessibility-tests/issues/26

Existing:

[REQUIRED]file-210
Open content: Open the test book in the Reading System.

Recommended:
Open content: Open a book in the reading system from bookshelf.
If the text book is not available in the bookshelf, then open any other book that is available.
Indicate Pass or Fail.

If the reading system also supports side loading, then please provide notes about the accessibility of the side loading feature.
 
### Add test: check if the UI TOC respects the content hierarchy   
https://github.com/daisy/epub-accessibility-tests/issues/35
 
Existing: not available (new test)

Recommended:

## Swap the order of page navigation tests   
https://github.com/daisy/epub-accessibility-tests/issues/36

Existing: 

[REQUIRED]nav-210
Navigate by reflowed page number.
This Navigation Test section of the book has 10 page breaks coded into it. However, other sections of this book do not have any page numbering and will flow into many pages depending upon the screen size, selected font, line spacing etc. Check if you can navigate to the different reflowed pages using any available command. 

Recommended test for replacing it:
[REQUIRED]nav-210
Navigate forward and backward through reflowed content: 
Use any control or command to navigate forward and backwards in the book content. Note that some reading systems may be displaying text in a scrolling view and navigation by screen or page may not be available.  

If you can move forwards and backwards in the book content by any means Using the selected Assistive Technology and Input method then this test passes.  

## Test the possibility of copying pieces of text for quotation and researching purposes

https://github.com/daisy/epub-accessibility-tests/issues/37
