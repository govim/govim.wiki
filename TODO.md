In addition to any listed [issues](https://github.com/myitcv/govim/issues), here are some more general points.

### `github.com/myitcv/govim/cmd/govim` 

* Full [`gopls`](https://github.com/golang/go/wiki/gopls) integration (in a rough order of "what's planned next"):
  * [`textDocument/didOpen`](https://github.com/Microsoft/language-server-protocol/blob/gh-pages/specification.md#didopentextdocument-notification-arrow_right)
  * [`textDocument/didChange`](https://github.com/Microsoft/language-server-protocol/blob/gh-pages/specification.md#didchangetextdocument-notification-arrow_right)
  * Once we have the above two hooked in, we will then be flowing open/edited buffers through `cmd/govim`. At this point we can fix the UTF-16 based column calculation for `Hover`
  * [`textDocument/documentSymbol`](https://github.com/Microsoft/language-server-protocol/blob/gh-pages/specification.md#document-symbols-request-leftwards_arrow_with_hook)
* Document how to debug with Vim channel logs, etc
* More tests
  * All the various command and autocmd attributes
  * Support quitting Vim from a `testscript` test in case this is useful

### `github.com/myitcv/govim`

* Properly handle exceptions in `govim` during tests
* Better approach to logging
