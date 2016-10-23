# Organization of Tests

The tests are organised in a folder/subfolder hierarchy, for e.g. block_level/blockquote, span_level/emphasis. Each subfolder contains a bunch of `.md` files that test different scenarios.

This is how the folder hierarchy looks like:

  * **Block-level elements:** Each subfolder contains tests for how the block-level element is parsed when standalone, and when intermingled with other blocks (i.e. followed by other blocks, containing other blocks, text that looks similar to other blocks, etc.).
      * Paragraph
      * atx-style header
      * setext header
      * Code block
      * Blockquote
      * Unordered list
      * Ordered list
      * Horizontal rule
  * **Span-level elements:**  Each subfolder contains tests for how the span-level element is parsed when standalone, and when intermingled with other spans.
      * Link
      * Emphasis
      * Code span
      * Image
      * Automatic links
  * **Text processing**
      * UTF-8: Tests for handling of multibyte UTF-8 sequences
      * UTF-8 BOM: Tests for handling of the leading byte-order-mark in UTF-8
  * **Mixing HTML with vfmd**
      * Verbatim container elements: Tests for including `pre`, `style` and `script` elements in vfmd.


