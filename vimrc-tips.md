[`minimal.vimrc`](https://github.com/myitcv/govim/blob/master/minimal.vimrc) shows the bare bones required in order to get `govim` up and running. This wiki includes some common settings that you might like to copy to your `.vimrc`.

#### Syntax highlighting

To turn on syntax highlighting for `*.go` files:

```vim
syntax on
```

#### Triggering "hover" information via a key mapping

Unfortunately it is not (currently) possible to trigger a balloon that shows [hover information](https://github.com/myitcv/govim/wiki/govim-plugin-API#%EF%B8%8F-hover-information) via a key mapping (this is covered by [#117](https://github.com/myitcv/govim/issues/117)). 

For this reason the `GOVIMHover` function is provided. It returns a string with the exact same contents of the hover information, but using the cursor position not the mouse position. 

You can create a mapping to echo this information to the status line for example:

```vim
nmap <buffer> <Leader>h : <C-u>echo GOVIMHover()<CR>
```

(See `:help mapleader` for details on the special `<Leader>` key)

#### Customising key mappings

`govim` defines some [default key mappings](https://github.com/myitcv/govim/blob/master/cmd/govim/ftplugin.go) within Go files. To override these, create an after-directory ftplugin:

```vim
" $HOME/.vim/after/ftplugin/go.vim

nnoremap <buffer> <silent> <C-]> :hide GOVIMGoToDef<cr>
```
