### What versions of Vim and Go are supported?

The official versions are most effectively summarised by the Travis build matrix:

https://github.com/myitcv/govim/blob/master/.travis.yml

`gvim` is supported but currently [not tested as part of CI](https://github.com/myitcv/govim/issues/71). 

Other combinations of Vim and Go may work.

Neovim is not supported.

### Why have you created `govim`? What is/was wrong with [`vim-go`](https://github.com/fatih/vim-go)?

Firstly, I would like to acknowledge all the work that [@fatih](https://github.com/fatih), [@bhcleek](https://github.com/bhcleek) and contributors have put into `vim-go`. It's a phenomenal effort.

Secondly, some history.

_Add detail here on the history of Vim, in particular channel support in Vim8, and how `vim-go` predates that._

With that said, `github.com/myitcv/govim/cmd/govim` is an _experiment_. It's an experiment that is looking to test the  hypothesis that writing Vim plugins in Go (to support developing in Go):

* will make for more readable/maintainable code
* will enable more people to contribute
* will allow common, intuitive, easy-to-understand building blocks to be created using Go primitives as opposed to VimScript primitives. i.e. we could provide a Go function/method that gets the current buffer contents rather than relying on knowledge that we need to evaluate the expression `join(getline(0, "$"), "\n")`
* will, over time, allow a more usable API to establish itself
* will allow for the use of existing developing tooling whilst working on `github.com/myitcv/govim/cmd/govim` (or any plugin that is build using `github.com/myitcv/govim` for that matter)