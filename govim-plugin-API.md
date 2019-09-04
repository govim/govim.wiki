## Status

Alpha: largely working, but there are a number of [`gopls` issues to be worked through/out](https://github.com/myitcv/govim/issues?q=is%3Aopen+is%3Aissue+label%3Aonhold).

## So what can the [`govim`](https://godoc.org/github.com/myitcv/govim/cmd/govim) plugin do?

`govim` is largely driven by [`gopls`](https://godoc.org/golang.org/x/tools/cmd/gopls), the Language Server Protocol server for Go.

#### ❇️ Hover information

Provide the user with more context  on the item under the mouse. Simply hover over an identifier with the mouse to see a popup with type/signature details. To trigger hover information via a key mapping, see [this tip](https://github.com/myitcv/govim/wiki/vimrc-tips#-tip-triggering-hover-information-via-a-key-mapping).

[<sup><sub>🎬</sub></sup> Demo](https://youtu.be/I_USZHU3Isg)

#### ❇️ Format-on-save

Automatically format `.go` files as they are saved. Configure which tool to use via the
`govim` config function using the `"FormatOnSave"` key.

The plugin default is:

```
call govim#config#Set("FormatOnSave", "goimports")
```

For the list of valid values see [the `go doc` for `FormatOnSave`](https://godoc.org/github.com/myitcv/govim/cmd/govim/config#FormatOnSave)

See [ the `config` package](https://godoc.org/github.com/myitcv/govim/cmd/govim/config) for more all valid options and more details.

[<sup><sub>🎬</sub></sup> Demo](https://youtu.be/AjSPcjRNXFI)

#### ❇️ Code completion

Provide completion suggestions at the cursor.

[<sup><sub>🎬</sub></sup> Demo](https://youtu.be/9Q-GIEZ52Sg)

#### ❇️ Go-to definition

Jump to the definition of the identifier under the cursor.

[<sup><sub>🎬</sub></sup> Demo](https://youtu.be/b9-QUhDE9Ug)

#### ❇️ Quickfix diagnostics

Code diagnostics (compile, vet errors and the like) in the quickfix window.

[<sup><sub>🎬</sub></sup> Demo](https://youtu.be/HI67P0_Zb7s)

#### ❇️ Find references

Find references to the identifier under the cursor. 

<sup><sub>🎬</sub></sup> _Demo to follow_

## Configuration

`govim` supports user-set configuration, via a `.vimrc` or similar. The variables that can be set are described in the [`config` package](https://godoc.org/github.com/myitcv/govim/cmd/govim/config).

## Work-in-progress

The following features are work-in-progress.

#### ✴️ Formatting a range

To follow in [#42](https://github.com/myitcv/govim/pull/42)

_<sup><sub>🎬</sub></sup> Demo to follow_

#### ✴️ AST-based syntax highlighting

To follow in [#24](https://github.com/myitcv/govim/pull/24). Use [`go/ast`](https://godoc.org/go/ast) to syntax highlight a file instead of Vim's regex-based syntax definitions. More accurate and potentially faster for very files.

_<sup><sub>🎬</sub></sup> Demo to follow_

