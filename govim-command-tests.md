Tests are written using [`testscript`](https://godoc.org/github.com/rogpeppe/go-internal/testscript) scripts. For each
script, an instance of Vim is started with the `govim` plugin. The Vim instance can be controlled using the `vim`
command. For example:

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

All arguments to `vim` should be Go [double-quote escaped](https://godoc.org/strconv#Quote) string literals, after
`testscript` word handling, variable expansion etc.

See the scripts in [`testdata`](https://github.com/myitcv/govim/tree/master/cmd/govim/testdata) for more ideas/examples.
