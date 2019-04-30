As I outlined in my [talk at Vim London](https://www.youtube.com/watch?v=qj81tDDqzrQ), I've focussed on `gopls` (and by extension, Go) in order to help quickly iterate on progress in `gopls`. Hence my goal is not "I don't want to support other languages/LSP implementations, ever"; rather, "I'm currently focussing on `gopls`".

There are parts of `govim` that are Go-specific. Below, I've tried to detail those here for anyone interested in exploring how it could be made language agnostic. This list is WIP:

* [`cmd/govim/testdata`](https://github.com/myitcv/govim/tree/master/cmd/govim/testdata) test scripts are all Go-specific
* the [launching of `gopls`](https://github.com/myitcv/govim/blob/45c91bd7c00945b74894643f592c05fd85752c5d/cmd/govim/main.go#L161) is arguably not exactly specific to `gopls`, but with zero arguments it assumes another LSP implementation talks JSON RPC over stdin/stdout
* the [module requirement on `golang.org/x/tools`](https://github.com/myitcv/govim/blob/45c91bd7c00945b74894643f592c05fd85752c5d/go.mod#L14) is Go-specific; we would need to refactor the Go-specific dependency and find Go-wrapped way in which to declare a versioned dependency on another LSP implementation. Having `govim` tied to a specific version of `gopls` has, thus far, been _incredibly_ valuable
* ...