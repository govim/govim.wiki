Tests for `github.com/myitcv/govim` and `github.com/myitcv/govim/cmd/govim` are written using [`testscript`](https://godoc.org/github.com/rogpeppe/go-internal/testscript) scripts. For each
script, an instance of Vim is started with the `govim` plugin. The Vim instance can be controlled using the `vim`
command. The `vim` command is based loosely on Vim's [channel commands](https://vimhelp.org/channel.txt.html#channel-commands):

```
redraw [force]
ex     COMMAND
normal COMMAND
expr   EXPRESSION
call   FUNC ARGS
```

`ARGS` should be a JSON array of arguments. All arguments to `vim` should be Go [double-quote escaped](https://godoc.org/strconv#Quote) string literals, after `testscript` word handling, variable expansion etc.

For example:

```bash
# get the line number of the last line
vim call line '[\"$\"]'

# evaluate expressions
vim expr '[1, 2, line(\"$\")]'

# run ex commands
vim ex 'w test'

# run normal commands
vim normal h

# cause vim to redraw
vim redraw
```

See the scripts in [`testdata`](https://github.com/myitcv/govim/tree/master/cmd/govim/testdata) for more ideas/examples.

### Running tests - using `cmd/go`

In order to run the `govim` tests, you will need need a working Vim installation (surprise, surprise). For more details, see [the wiki entry on minimum version requirements](https://github.com/myitcv/govim/wiki/FAQ#what-versions-of-vim-and-go-are-supported-with-govim).

You will also need to set the `VIM_FLAVOR` environment variable to one of:

* `vim`
* `gvim`

Then you should be all set:

```
$ go test -short github.com/myitcv/govim/...
ok      github.com/myitcv/govim 1.377s
ok      github.com/myitcv/govim/cmd/govim       6.185s
...
```

### Running tests - inside Docker

If you don't want to have to go through the rigmarole of installing Vim (perhaps you've made a change to `gopls` and want to verify everything still "works"), then you can use [Docker CE](https://docs.docker.com/install/).

```
$ git clone https://github.com/myitcv/govim
$ cd govim
$ ./_scripts/buildGovimImage.sh
$ ./_scripts/runDockerRun.sh
```

_Note: `./_scripts/buildGovimImage.sh` only needs to be re-run after updating the commit of `govim` you are referencing._

If you want to run the tests against a different version of `golang.org/x/tools`, then simply `go get` that version prior to running `./_scripts/runDockerRun.sh`:

```
$ go get golang.org/x/tools@master
$ ./_scripts/runDockerRun.sh
```

If you want to run vs a local checkout/commit of `golang.org/x/tools`, that will have to be a subdirectory of the `govim` checkout itself (this is a Docker restriction on mounts):

```
$ git clone https://go.googlesource.com/tools
$ go mod edit -replace golang.org/x/tools=./tools
$ ./_scripts/runDockerRun.sh
```