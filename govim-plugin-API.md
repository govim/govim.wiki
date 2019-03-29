So what can the [`govim`](https://godoc.org/github.com/myitcv/govim/cmd/govim) plugin do?

* [`gopls`](https://github.com/golang/go/wiki/gopls) integration:
  * hover support ([demo](https://youtu.be/ttlGg9GBoDw))
  * buffer changes being automatically sent to `gopls`
  * format on save
  * ...
* A friendly function `GOVIMHello()`
* A friendly command `:GOVIMHello`

### Configuration

`govim` supports user-set configuration. The variables that can be set are described in the [`github.com/myitcv/govim/cmd/govim/config` package](https://godoc.org/github.com/myitcv/govim/cmd/govim/config).

### WIP

Basic AST-based syntax highlighting will land in [#24](https://github.com/myitcv/govim/pull/24). Editing a `.go` file should trigger the syntax highlighting (disable other plugins like `vim-go` to see the results).

