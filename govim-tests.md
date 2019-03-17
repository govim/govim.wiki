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
