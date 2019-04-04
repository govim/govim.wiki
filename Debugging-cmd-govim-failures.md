The best way to debug a failure scenario is to run `github.com/myitcv/govim/cmd/govim` as a server:

```
$ GOVIMTEST_SOCKET=localhost:8080 $(go list -f={{.Target}} github.com/myitcv/govim/cmd/govim) -tail \
  $(go list -f={{.Target}} golang.org/x/tools/cmd/gopls)
```

Then (in another terminal) start Vim using:

```
$ GOVIMTEST_SOCKET=localhost:8080 vi
```

You will see fairly extensive output in the terminal running `github.com/myitcv/govim/cmd/govim`