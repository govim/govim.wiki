In addition to any listed [issues](https://github.com/myitcv/govim/issues), here are some more general points.

### `github.com/myitcv/govim/cmd/govim` 

* Full [`gopls`](https://github.com/golang/go/wiki/gopls) integration (in a rough order of "what's planned next"):
  * [`textDocument/documentSymbol`](https://microsoft.github.io/language-server-protocol/specification#textDocument_documentSymbol)
* Document how to debug with Vim channel logs, etc
* More tests
  * All the various command and autocmd attributes
  * Support quitting Vim from a `testscript` test in case this is useful

### `github.com/myitcv/govim`

* Properly handle exceptions in `govim` during tests
* Better approach to logging
