### `github.com/myitcv/govim/cmd/govim` 

* Automatically preface all functions and commands with `GOVIM` name
* Work out how to handle the fact that the plugin is loaded "async", so we miss a load of events on startup (i.e. `BufReadPost` of the file we are editing; this event never makes it to `govim`)
* Document how to debug with Vim channel logs, etc
* More tests
  * All the various command and autocmd attributes
  * Support quitting Vim from a `testscript` test in case this is useful
* Work out what the best/right thing to do with respect to turning off `syntax` is. i.e. we need it for the purposes of defining syntax highlighting groups etc, but then _don't_ want to use the `go.vim`. Maybe we need to use `syntax clear` when reading a `*.go` buffer?

### `github.com/myitcv/govim`

* Work out whether/how we want to allow the user to specify `!` when specifying a command/autocmd, i.e. to override the previous command/event hander. At the moment we assume all commands override, but that autocmds do not.
* Properly handle exceptions in `govim` during tests
* Better approach to logging
