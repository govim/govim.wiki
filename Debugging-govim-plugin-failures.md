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
    TextDocument: protocol.TextDocumentIdentifier{URI:"file:///home/myitcv/gostuff/src/github.com/myitcv/govim/govim.go"},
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

Another way to debug a failure scenario is to run `github.com/myitcv/govim/cmd/govim` as a server from within the plugin directory (which depends on how you installed `govim`):

```
$ go install github.com/myitcv/govim/cmd/govim golang.org/x/tools/cmd/gopls
$ export GOVIMTEST_SOCKET=localhost:8080 
$ $(go list -f={{.Target}} github.com/myitcv/govim/cmd/govim) -tail \
    $(go list -f={{.Target}} golang.org/x/tools/cmd/gopls)
```

Then (in another terminal) start Vim using:

```
$ GOVIMTEST_SOCKET=localhost:8080 vi
```

You will see fairly extensive output in the terminal running `github.com/myitcv/govim/cmd/govim`