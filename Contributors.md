Flesh out notes for contributors:

* Issue/PR gardening including
  * Name prefix strategy
  * [WIP] prefix for PRs
  * Labels
  * Milestones
* Wiki contributions
* ...


### The build matrix (WIP)
* the [Travis build matrix](https://github.com/myitcv/govim/blob/master/.travis.yml) is code generated
* [`genconfig.go`](https://github.com/myitcv/govim/blob/master/_scripts/genconfig.go) does the generation, along with code generating a [bash script with version information](https://github.com/myitcv/govim/blob/master/_scripts/gen_maxVersions_genconfig.bash)
* `genconfig.go` should really be a main package on its own, but I digress
* the config for this code generation lives in [`testsetup`](https://github.com/myitcv/govim/blob/master/testsetup/testsetup.go)
* this also allows us to easily add custom logic if required... but for now it's a simple `n x m` matrix
* once you have tweaked the values necessary, `go generate` in the root of the repo
* generate the new Docker images using `_scripts/rebuildDockerImages.sh` (this requires [vbash](https://github.com/myitcv/vbash) installed). It also requires you to set GH_USER & GH_TOKEN, and if you set them to empty strings you might end up hitting the rate limit of github (things will work if you didn't hit the limit).
* to then try out the latest Go + Vim combination locally via Docker, you need to first build the image that will be used for testing (it "localises the generic image). Do this via `./_scripts/buildGovimImage.sh`
* then `./_scripts/runDockerRun.sh` to run the tests via that local Docker image
* then `./_scripts/publishDockerImages.sh` to push those new images to Docker hub (permission required for this)
* now you can create a PR with the new `.travis.yml` and other associated changes
* the CI build for this PR will then use the newly-pushed Docker images