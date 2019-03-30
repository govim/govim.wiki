In addition to any listed [issues](https://github.com/myitcv/govim/issues), here are some more general points.

### `github.com/myitcv/govim/cmd/govim` 

* Full [`gopls`](https://github.com/golang/go/wiki/gopls) integration (in a rough order of "what's planned next"):
  * Any outstanding methods otherwise implemented in https://github.com/golang/tools/blob/master/internal/lsp/server.go
  * Properly handle buffers being closed in Vim with an according `DidClose` notification
* Document how to debug with Vim channel logs, etc
* More tests
  * Add ability to write tests that call `feedkeys()`
  * All the various command and autocmd attributes
  * Support quitting Vim from a `testscript` test in case this is useful

### `github.com/myitcv/govim`

* Properly handle exceptions in `govim` during tests
* Better approach to logging
