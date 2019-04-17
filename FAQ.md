### What versions of Vim and Go are supported with `govim`?

The supported versions of Vim/GVim are most effectively summarised by the Travis build matrix:

https://github.com/myitcv/govim/blob/master/.travis.yml

Other combinations of Vim and Go may work.

For advice on building Vim from source, see [here](https://github.com/Valloric/YouCompleteMe/wiki/Building-Vim-from-source)

Neovim is not supported; see [#121](https://github.com/myitcv/govim/issues/121) for discussion about potentially adding such support.

### What do I need in my `.vimrc`?

Assuming you have the plugin [installed correctly](https://github.com/myitcv/govim/blob/master/README.md), a minimal `.vimrc` is shown in:

https://github.com/myitcv/govim/blob/master/testdriver/test.vim

This exact file is used as the basis for all of the automated tests, so it will always be current.

### Why have you created `govim`? What is/was wrong with [`vim-go`](https://github.com/fatih/vim-go)?

Firstly, I would like to acknowledge all the work that [@fatih](https://github.com/fatih), [@bhcleek](https://github.com/bhcleek) and contributors have put into `vim-go`. It's a phenomenal effort.

Secondly, some history. `vim-go` predates the [channel support](https://vimhelp.org/channel.txt.html) in Vim8. As such the way it emerged and evolved is very much a function of the world that existed back in 2014.

With that said, there is absolutely nothing wrong with `vim-go`! Indeed, `vim-go` is also using `gopls` for some commands/functionality.

`github.com/myitcv/govim/cmd/govim` is an _experiment_. It's an experiment that is looking to test the  hypothesis that writing Vim plugins in Go (to support developing in Go):

* will make for more readable/maintainable code
* will enable more people to contribute
* will allow common, intuitive, easy-to-understand building blocks to be created using Go primitives as opposed to VimScript primitives. i.e. we could provide a Go function/method that gets the current buffer contents rather than relying on knowledge that we need to evaluate the expression `join(getline(0, "$"), "\n")`
* will, over time, allow a more usable API to establish itself
* will allow for the use of existing developing tooling whilst working on `github.com/myitcv/govim/cmd/govim` (or any plugin that is build using `github.com/myitcv/govim` for that matter)

### Is anyone actually using `govim`? 

At least one person ([me](https://github.com/myitcv)!) is using it 100% of the time, as a direct replacement for `vim-go`. Yes there are rough edges, but it's easy(ish) to iron out those rough edges, and the speed benefits of `gopls` make it vastly preferable.