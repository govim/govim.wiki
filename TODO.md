In addition to any listed [issues](https://github.com/myitcv/govim/issues), here are some more general points.

### `github.com/myitcv/govim/cmd/govim` 

* Work out the structure of the plugin, remembering that function calls, commands and autocmds are all "called back" in Go routines (see below), i.e. what ordering there was is now lost
  * If we get a rapid succession of changes to a buffer, we can "collapse" the changes
  * Only really matters that we re-parse after the "last" change in such a sequence
  * Only makes sense to have one go routine at any given time re-parsing a buffer, else we should simply discard the result from the earlier parses in a sequence and apply the last
* Document how to debug with Vim channel logs, etc
* More tests
  * All the various command and autocmd attributes
  * Support quitting Vim from a `testscript` test in case this is useful

### `github.com/myitcv/govim`

* Confirm whether or not the approach of firing function/command/autocmd handlers in Go routines makes sense. Because by doing so we lose any ordering of the calls/events. The alternative is a single Go routine that calls each handler in turn and blocks until it returns, thereby forcing the developer to fire a go routine in every handler, sending a result down a channel or performing some callback to send the result. The latter is far less attractive in terms of developer experience, but we shall see
* Properly handle exceptions in `govim` during tests
* Better approach to logging
