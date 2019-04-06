This list has now largely been converted to open [issues](https://github.com/myitcv/govim/issues).

### Test wish list

* Negative tests for all features, i.e. trying to format/save a file with syntax errors, trying to complete a program that does not (sufficiently) type check ([#82](https://github.com/myitcv/govim/pull/82))
* Tests for where actions are applied to buffers that are not yet files on disk, e.g. format on save [#85](https://github.com/myitcv/govim/pull/85)

### Docs wish list

* Note about how when the plugin runs for the first time it uses `go` from your path to install itself
* Note about using `GOVIMPluginInstall` to force re-installation
