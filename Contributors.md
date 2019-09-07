Contributions are very much welcome in the form of:

* feedback
* issues
* pull requests

See [`govim` tests](https://github.com/govim/govim/wiki/govim-tests) for details on how the modules in this repository
are tested.

### Mailing list

[`govim-dev`](https://groups.google.com/forum/#!forum/govim-dev) is a development list for `govim`. Please feel free to join this list.

### Issue/Pull Request gardening

* We follow the Go project's [commit message guidelines](https://golang.org/doc/contribute.html#commit_messages)
* When creating a pull request, using the prefix `[WIP]` indicates that the PR is work-in-progress. It also has the effect of only running CI tests for the latest Vim and Go versions
* We use [labels](https://github.com/govim/govim/labels) to categorise issues
* We use two [milestones](https://github.com/govim/govim/milestones) to schedule work on issues: `Next` and `Unplanned`. `Next` indicates something is being looked at (soon), `Unplanned` is everything else

### The build matrix (WIP)
* the [Travis build matrix](https://github.com/govim/govim/blob/master/.travis.yml) is code generated
* [`genconfig.go`](https://github.com/govim/govim/blob/master/_scripts/genconfig.go) does the generation, along with code generating a [bash script with version information](https://github.com/govim/govim/blob/master/_scripts/gen_maxVersions_genconfig.bash)
* `genconfig.go` should really be a main package on its own, but I digress
* the config for this code generation lives in [`testsetup`](https://github.com/govim/govim/blob/master/testsetup/testsetup.go)
* this also allows us to easily add custom logic if required... but for now it's a simple `n x m` matrix
* once you have tweaked the values necessary, `go generate` in the root of the repo
* generate the new Docker images using `_scripts/rebuildDockerImages.sh` (this requires [vbash](https://github.com/myitcv/vbash) installed). It also requires you to set GH_USER & GH_TOKEN, and if you set them to empty strings you might end up hitting the rate limit of github (things will work if you didn't hit the limit).
* to then try out the latest Go + Vim combination locally via Docker, you need to first build the image that will be used for testing (it "localises the generic image). Do this via `./_scripts/buildGovimImage.sh`
* then `./_scripts/runDockerRun.sh` to run the tests via that local Docker image
* then `./_scripts/publishDockerImages.sh` to push those new images to Docker hub (permission required for this)
* now you can create a PR with the new `.travis.yml` and other associated changes
* the CI build for this PR will then use the newly-pushed Docker images