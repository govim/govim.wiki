So what can the [`govim`](https://godoc.org/github.com/myitcv/govim/cmd/govim) plugin do?

At the moment, not very much!

* Basic AST-based syntax highlighting will land in [#24](https://github.com/myitcv/govim/pull/24)
* A friendly function `GOVIMHello()`
* A friendly command `:GOVIMHello`

Editing a `.go` file should trigger the syntax highlighting (disable other plugins like `vim-go` to see the results).

