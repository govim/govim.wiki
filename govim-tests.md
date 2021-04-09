Tests for `github.com/govim/govim` and `github.com/govim/govim/cmd/govim` are written using [`testscript`](https://godoc.org/github.com/rogpeppe/go-internal/testscript) scripts. For each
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

See the scripts in [`testdata`](https://github.com/govim/govim/tree/main/cmd/govim/testdata) for more ideas/examples.

### The structure of `cmd/govim/testdata`

The `cmd/govim/testdata` directory contains a number of directories that represent different scenarios. We define a scenario loosely as a `govim` configuration used when `govim` starts. Some configuration settings can only be set at startup (this is generally a limitation of `gopls` as opposed to `govim`). Hence, where we are writing a test that exercises that configuration value, we generally require a different scenario.

A scenario directory contains:

* a `user_config.json` configuration file
* various `*.txt` `testscript` tests

The `user_config.json` file represents a JSON encoded value of the `govim` [`Config`](https://pkg.go.dev/github.com/govim/govim/cmd/govim/config#Config) type. This value is loaded as if the user had set such values when `govim` starts for each `*.txt` `testscript` test within a scenario directory. 


### Running tests - using `cmd/go`

To run tests via `cmd/go` you can either:

* use a local Vim installation
  * ensure you meet the [minimum version requirements](https://github.com/govim/govim/wiki/FAQ#what-versions-of-vim-and-go-are-supported-with-govim)
  * set the `VIM_FLAVOR` environment variable to either `vim` or `gvim`
  * run the tests, e.g.:

```
go test -short github.com/govim/govim/...
```

* use [`dockexec`](https://github.com/mvdan/dockexec)
  * install [Docker CE](https://docs.docker.com/install/)
  * install `dockexec`
  * identify what version of Go and Vim you want to test with from [the build matrix](https://github.com/govim/govim/blob/main/.travis.yml)
  * run the tests, substituting Go and Vim versions as appropriate, and setting `VIM_FLAVOR` to either `vim` or `gvim`:

```
go test -exec="dockexec govim/govim:latest-vim -t -e VIM_FLAVOR=vim" -count=1 -v -short ./...
```

If you want to use `gopls` from your `PATH` instead do:

```
go test -exec="dockexec govim/govim:latest-vim -t -e VIM_FLAVOR=vim -v $(which gopls):/usr/local/bin/gopls -e GOVIM_USE_GOPLS_FROM_PATH=true" -count=1 -v -short ./...
```

_Note the first time you run tests via `dockexec`, it might take some time to download the requisite Docker images._

### Running tests - inside Docker

If you don't want to have to go through the rigmarole of installing Vim (perhaps you've made a change to `gopls` and want to verify everything still "works"), then you can use [Docker CE](https://docs.docker.com/install/).

```bash
$ git clone https://github.com/govim/govim
$ cd govim
$ ./_scripts/buildGovimImage.sh
$ ./_scripts/runDockerRun.sh
```

_Note: `./_scripts/buildGovimImage.sh` only needs to be re-run after updating the commit of `govim` you are referencing._

### Running against a different version of `golang.org/x/tools`/`golang.org/x/tools/gopls`

If you want to run the tests against a different version of `golang.org/x/tools`, then simply `go get` that version and revendor prior to running the tests (either via `cmd/go` or Docker):

```bash
$ go get golang.org/x/tools@master
$ ./_scripts/revendorToolsInternal.sh
# run tests
```

If you want to run vs a local checkout/commit of `golang.org/x/tools`, this will have to be a subdirectory of the `govim` checkout itself (this is a Docker restriction on mounts):

```
$ git clone https://go.googlesource.com/tools
$ go mod edit -replace golang.org/x/tools=./tools -replace golang.org/x/tools/gopls=./tools/gopls
$ ./_scripts/revendorToolsInternal.sh
# run tests
```

### Improving your code/debug iteration speed

Some of the `govim` plugin testscripts are slow. Therefore running `go test -short` is your friend.

If you want to run a specific test script, then use `go test -run`, for example to run the `cmd/govim/testdata/stringfn.txt` testscript:

```
$ go test -run 'TestScripts/scripts/^stringfn$' ./cmd/govim
```

### Debugging test failures

The output of `go test` gives a clear indication of which tests/testscripts have failed. For example:

```
$ go test -short -count=1 github.com/govim/govim/...
ok      github.com/govim/govim 0.864s
--- FAIL: TestScripts (4.21s)
    --- FAIL: TestScripts/scripts (0.00s)
        --- FAIL: TestScripts/scripts/stringfn (1.09s)
            testscript.go:308:
                # Test that GOVIMStringFn works
                # No range (0.831s)
                > vim ex 'e main.go'
                > vim ex 'call cursor(7,1) | GOVIMStringFn crypto/sha256.Sum256 encoding/hex.EncodeToString'
                > vim ex 'w'
                > cmp main.go main.go.golden1
                [diff -main.go +main.go.golden1]
                 package main

                 import "fmt"

                 func main() {
                        fmt.Println(`
                -9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
                +rubbish
                 `)
                        fmt.Println("test")
                 }

                FAIL: testdata/stringfn.txt:7: main.go and main.go.golden1 differ

FAIL
FAIL    github.com/govim/govim/cmd/govim       4.226s
...
```

The simplest way to debug such a failure is to run the specific script and enable `govim` logging to stderr:

```
$ GOVIM_TESTSCRIPT_STDERR=true go test -count=1 -v -run 'TestScripts/scripts/^stringfn$' ./cmd/govim
=== RUN   TestScripts
=== RUN   TestScripts/scripts
=== RUN   TestScripts/scripts/stringfn
=== PAUSE TestScripts/scripts/stringfn
=== CONT  TestScripts/scripts/stringfn
Waiting for govim connection on 127.0.0.1:33147...
...
```

### Cron tests against `gopls`/`x/tools` `master`

There is a daily cron-triggered build of `govim` `main` which tests against the `@master` version of `golang.org/x/tools/gopls` and `golang.org/x/tools`:

https://travis-ci.org/govim/govim/builds

Search for the builds that say `CRON` (there doesn't appear to be a way to filter the build list). Build notifications for failed builds also get sent to [`govim-dev`](https://groups.google.com/forum/#!forum/govim-dev).
