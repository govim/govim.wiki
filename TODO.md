* ~Make this repo a Vim8 plugin~
* ~Extract the `govim` type and implementation to `github.com/myitcv/govim`~
* ~Extract the test driver that uses `github.com/myitcv/govim` to `github.com/myitcv/govim/testdriver`~
* Implement support for defining:
  * ~range-based functions~
  * ~commands~
  * ~auto-cmds~
* ~Fix the fact that tests hang if there is an error during `init`~
* Work out whether/how we want to allow the user to specify `!` when specifying a command/autocmd, i.e. to override the previous command/event hander. At the moment we assume all commands override, but that autocmds do not.
* Work out how to handle the fact that the plugin is loaded "async", so we miss a load of events on startup (i.e. `BufReadPost` of the file we are editing; this event never makes it to `govim`)
* Properly handle exceptions in `govim` during tests
* Better approach to logging
* Document how to debug with Vim channel logs, etc
* More tests
  * All the various command and autocmd attributes
  * Support quitting Vim from a `testscript` test in case this is useful
