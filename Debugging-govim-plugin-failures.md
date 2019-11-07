### First things first!

First things first, make sure it's `govim` causing the problem! The simplest way to do this is to disable all plugins _except_ `govim` and then try and repro the problem. If you can still reproduce the problem [create an issue](https://github.com/govim/govim/issues/new). If the problem has gone away, start re-enabling plugins and work out which plugin(s) is (are) causing the problem. It might still be worth creating an issue at this point so the `govim` authors and others are aware of potential conflicts between plugins (it still might be a `govim` bug).

### Setting `gopls` flags

As of [35c32a5](https://github.com/govim/govim/commit/35c32a559f17b415543c62f4494c02de795a0c08), `GOVIM_GOPLS_FLAGS` can be set to pass additional flags to `gopls`. 

For example, to look at traces in `gopls`:

```
export GOVIM_GOPLS_FLAGS="-ocagent=http://localhost:55678 -debug=localhost:6060"
```

Then follow the instructions [here](https://github.com/myitcv/gopls_debug) to use Jaeger to inspect traces.


### Log files

The location of logfile locations is given by the `:GOVIMLogfilePaths` command:

```
Vim channel logfile: /tmp/vim_channel_log_20190613_1825_33_5d8dDgaGMuQV
govim logfile: /tmp/govim_log_20190613_1825_33_227276774
gopls logfile: /tmp/gopls_log_20190613_1825_34_245781517
```

The `govim` log file captures all messages sent to/from `gopls` and Vim/Gvim; the Vim channel log file captures all the messages sent to/from `govim`. The `gopls` logfile captures all `gopls` activity, including its version of messages sent to/from `govim`.

Each line of the `govim` logfile is prefixed with the time of the log message. Some log lines are multi-line, in which case the exact same time prefix is used for each line (to retain alignment and make for easy reading/parsing). Multi-line messages to/from either `gopls`/`vim`/`gvim` are presented in blocks, e.g. (time prefix stripped for easy of reading):

```
gopls server start =======================
gopls.Hover() call; params:
&protocol.TextDocumentPositionParams{
    TextDocument: protocol.TextDocumentIdentifier{URI:"file:///home/myitcv/gostuff/src/github.com/govim/govim/govim.go"},
    Position:     protocol.Position{Line:42, Character:6},
}
gopls server end =======================
gopls server start =======================
gopls.Hover() return; err: <nil>; res:
&protocol.Hover{
    Contents: protocol.MarkupContent{Kind:"markdown", Value:"```go\nfunc (Govim).ChannelEx(expr string) error\n```"},
    Range:    &protocol.Range{
        Start: protocol.Position{Line:42, Character:1},
        End:   protocol.Position{Line:42, Character:10},
    },
}
gopls server end =======================
vim start =======================
sendJSONMsg: [0,[27,"call","balloon_show",["func (Govim).ChannelEx(expr string) error"]]]
vim end =======================
vim start =======================
recvJSONMsg: ["callback",27,["",0]]
vim end =======================
```

This way you can then use `awk` or similar to filter messages sent to/from either/both side(s):

```
$ cat logfile | awk '/gopls (server|client) start =======================$/{flag=1}/gopls (server|client) end =======================$/{print;flag=0}flag'
```

or for the non-inclusive version:

```
$ cat logfile | awk '/gopls (server|client) start =======================$/{flag=1;next}/gopls (server|client) end =======================$/{flag=0}flag'
```

The block identifiers are:

* `vim`
* `gopls server`
* `gopls client`

### Running `govim` as a server

Another way to debug a failure scenario is to run `github.com/govim/govim/cmd/govim` as a server from within the plugin directory (which depends on how you installed `govim`):

```
$ go install github.com/govim/govim/cmd/govim golang.org/x/tools/cmd/gopls
$ export GOVIMTEST_SOCKET=localhost:8080 
$ $(go list -f={{.Target}} github.com/govim/govim/cmd/govim) -tail \
    $(go list -f={{.Target}} golang.org/x/tools/cmd/gopls)
```

Then (in another terminal) start Vim using:

```
$ GOVIMTEST_SOCKET=localhost:8080 vi
```

You will see fairly extensive output in the terminal running `github.com/govim/govim/cmd/govim`

### Running a custom version of `gopls`

`govim` requires (pins) to a specific version of `gopls` in order to ensure consistent, reproducible behaviour. However there might be times when you need/want to specify a different version of `gopls`. On the understanding this is totally unsupported, please see the following instructions.

Start by changing into the directory where `govim` is installed. This is clearly a function of how you [installed `govim`](https://github.com/govim/govim/blob/master/README.md#govim---go-development-plugin-for-vim8). For example with Vim8 packages you would:

```
cd ~/.vim/pack/plugins/start/govim
```

You now have two options:

* `go get` a version of `gopls` and `x/tools`:

```
go get golang.org/x/tools/gopls@latest golang.org/x/tools@latest
```

* work from a local checkout of https://go.googlesource.com/tools (assumed to be at `/path/to/golang.org/x/tools`). This is useful if you need to try out a pending CL. Use this local checkout by:

```
go mod edit -replace golang.org/x/tools=/path/to/golang.org/x/tools -replace golang.org/x/tools/gopls=/path/to/golang.org/x/tools/gopls
```

Then launch Vim via:

```
GOVIM_ALWAYS_INSTALL=true vi
```

To "undo" this change, simply `git checkout .` from the directory where `govim` is installed. Then relaunch Vim via:

```
GOVIM_ALWAYS_INSTALL=true vim
```

Once you have re-run Vim once in this way you can return to launching in the usual way, i.e. with no `GOVIM_ALWAYS_INSTALL` env variable override.