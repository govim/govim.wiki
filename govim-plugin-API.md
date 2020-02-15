## Status

Alpha: largely working, but there are a number of [`gopls` issues to be worked through/out](https://github.com/govim/govim/issues?q=is%3Aopen+is%3Aissue+label%3Aonhold).

## So what can the [`govim`](https://godoc.org/github.com/govim/govim/cmd/govim) plugin do?

`govim` is largely driven by [`gopls`](https://pkg.go.dev/golang.org/x/tools/gopls?tab=overview), the Language Server Protocol server for Go.

#### ❇️ Hover information

Provide the user with more context  on the item under the mouse. Simply hover over an identifier with the mouse to see a popup with type/signature details. To trigger hover information via a key mapping, see [this tip](https://github.com/govim/govim/wiki/vimrc-tips#-tip-triggering-hover-information-via-a-key-mapping).

[<sup><sub>🎬</sub></sup> Demo](https://youtu.be/I_USZHU3Isg)

#### ❇️ Format-on-save

Automatically format `.go` files as they are saved. Configure which tool to use via the
`govim` config function using the `"FormatOnSave"` key.

The plugin default is:

```
call govim#config#Set("FormatOnSave", "goimports")
```

For the list of valid values see [the `go doc` for `FormatOnSave`](https://godoc.org/github.com/govim/govim/cmd/govim/config#FormatOnSave)

See [ the `config` package](https://godoc.org/github.com/govim/govim/cmd/govim/config) for more all valid options and more details.

[<sup><sub>🎬</sub></sup> Demo](https://youtu.be/AjSPcjRNXFI)

#### ❇️ Code completion

Provide completion suggestions at the cursor. Code completion is triggered by the key combination `<C-x><C-o>` (see `:help i_CTRL-X_CTRL-O`) which translates as "holding down the left control key, press `x` and then `o`". If you prefer you can define a different key combination to trigger completion, or alternatively some plugins allow you to have completion be auto-triggered as you type. Unimported completions are also available, for example:


```go
package main

func main() {
    fmt.Prin_
}
```

Attempting completion with the cursor at the position indicated by `_` will result in the candidates `Print`, `Printf` and `Println` being offered. On selecting one of the options, the `"fmt"` import will automatically be added.

[<sup><sub>🎬</sub></sup> Demo](https://youtu.be/9Q-GIEZ52Sg)

#### ❇️ Go-to definition

Jump to the definition of the identifier under the cursor. Go-to definition is triggered by the `<C-]>` combination which translates as "holding down the left control key, press `]`". Alternatively you can use `<C-LeftMouse>`. To jump back to the usage site, use `<C-t>` or `<C-RightMouse>`. These default mappings are defined [here](https://github.com/govim/govim/blob/master/ftplugin/go.vim). 

[<sup><sub>🎬</sub></sup> Demo](https://youtu.be/b9-QUhDE9Ug)

#### ❇️ Quickfix diagnostics

Code diagnostics (compile, vet errors and the like) in the quickfix window. The quickfix window does not open by default. Instead you need to use `:cwindow`, which will open the quickfix window but only if there are errors. If the focus shifting of `:cwindow` and `:copen` is frustrating for you, see [this tip](https://github.com/govim/govim/wiki/vimrc-tips#-tip-mapping-to-open-quickfix-window-without-shifting-focus)

[<sup><sub>🎬</sub></sup> Demo](https://youtu.be/HI67P0_Zb7s)

#### ❇️ Find references

Find references to the identifier under the cursor. Simply call the `:GOVIMReferences` command, and the quickfix window will be populated with all references to the identifier, with the definition always listed first.

<sup><sub>🎬</sub></sup> _Demo to follow_

#### ❇️ Renaming symbols

Rename the symbol under the cursor. Simply call the `:GOVIMRename` command and you will be prompted for a new name.

<sup><sub>🎬</sub></sup> _Demo to follow_

#### ❇️ Using standard library string functions

When working in Vim, it's common to find yourself thinking "if only I could call function `X` from the standard library on the text I have selected."

With the `GOVIMStringFn` that's possible. Consider the following example:

```go
var r = regexp.MustCompile(`This is a test. What happens to / in here?`)
```

If we visually select (using `<C-v>` in normal mode) the text block between the back-ticks and then call:

```
:'<,'>GOVIMStringFn regexp.QuoteMeta
```

we will be left with:

```go
var r = regexp.MustCompile(`This is a test\. What happens to / in here\?`)
```

A [limited number](https://github.com/govim/govim/blob/master/cmd/govim/internal/stringfns/stringfns.go) of `string` and `[]byte`-based standard library functions are currently supported. Please [raise issues](https://github.com/govim/govim/issues/new) if you find critical functions missing.

<sup><sub>🎬</sub></sup> _Demo to follow_

#### ❇️ AST-oriented motions

Move the cursor relative to the Go AST representation of the buffer contents. Vim defines some useful motions, for example `]]` (which can take a count) moves the cursor forward to the next `{` character in the first column (see `:help object-motions` for more information). However, we can be more precise with these motion definitions and talk in terms of the AST representation of the buffer we are editing.  The [`go/ast`](https://godoc.org/go/ast) package declares the types used to represent syntax trees for Go packages. `govim` now defines `]]` to be "move forward to the next start of a [file-level declaration](https://godoc.org/go/ast#Decl), i.e. [general (import, const, var or type)](https://godoc.org/go/ast#GenDecl) or [function](https://godoc.org/go/ast#FuncDecl) declaration. For the full list of motions currently defined, see [here](https://github.com/govim/govim/blob/master/ftplugin/go.vim).

<sup><sub>🎬</sub></sup> _Demo to follow_

#### ❇️ Suggested fixes

Popup with suggested fixes to diagnostics. Some diagnostics also comes with suggested fixes, for example if you try to assign a variable itself a diagnostics warning "self-assignment of x to x" will appear. If you call `":GOVIMSuggestedEdits"` with the cursor on that line, a popup will show a list of suggested edits.
Press `<Enter>` to apply the edit or `<Esc>` to close the popup without applying.
If there are more than one diagnostic with suggested fixes on the same row, `<C-n>` and `<C-p>` cycle between the popups.

## Configuration

`govim` supports user-set configuration, via a `.vimrc` or similar. The variables that can be set are described in the [`config` package](https://godoc.org/github.com/govim/govim/cmd/govim/config).

## Work-in-progress

The following features are work-in-progress.

#### ✴️ Formatting a range

To follow in [#42](https://github.com/govim/govim/pull/42)

_<sup><sub>🎬</sub></sup> Demo to follow_

#### ✴️ AST-based syntax highlighting

To follow in [#24](https://github.com/govim/govim/pull/24). Use [`go/ast`](https://godoc.org/go/ast) to syntax highlight a file instead of Vim's regex-based syntax definitions. More accurate and potentially faster for very files.

_<sup><sub>🎬</sub></sup> Demo to follow_

