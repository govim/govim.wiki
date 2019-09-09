Contributions are very much welcome in the form of:

* feedback
* issues
* pull requests

See [`govim` tests](https://github.com/govim/govim/wiki/govim-tests) for details on how the modules in this repository
are tested.

### Mailing list

[`govim-dev`](https://groups.google.com/forum/#!forum/govim-dev) is a development list for `govim`. Please feel free to join this list.

### Issue gardening

* We use [labels](https://github.com/govim/govim/labels) to categorise issues
* We use two [milestones](https://github.com/govim/govim/milestones) to schedule work on issues: `Next` and `Unplanned`. `Next` indicates something is being looked at (soon), `Unplanned` is everything else

### Pull request contributions

Pull requests are always gratefully received 😄! If you are unsure about a particular change, please feel free to [raise an issue](https://github.com/govim/govim/issues/new) or contact contributors via [the `govim-dev` mailing list](https://groups.google.com/forum/#!forum/govim-dev). 

The major points to note are:

* We follow the Go project's [commit message guidelines](https://golang.org/doc/contribute.html#commit_messages)
* When creating a pull request, using the prefix `[WIP]` indicates that the PR is work-in-progress. It also has the effect of only running CI tests for the latest Vim and Go versions
* We always ask the pull request author to squash commits prior to merging

Just to expand on that last point.

Like the Go project, we do not use merge commits, instead preferring a linear commit history:

```
$ git log
commit 40a414920272565dd9dcda9de5009a492858e66d
Author:     Paul Jolly <paul@myitcv.io>
AuthorDate: Sun Sep 8 16:09:22 2019 +0100

    ci: never notify for successful builds, only notify on failure (#513)

    Further attempt to get our Travis email notification setup "right" now
    that we are using the govim-dev+ci group for build notifications

commit 5142cedf41cb29ad858f4fcc98e25a1b39af7fc5
Author:     Pontus Leitzler <leitzler@users.noreply.github.com>
AuthorDate: Sat Sep 7 23:46:34 2019 +0200

    deps: update rogpeppe/go-internal to v1.3.2 (#511)

commit 9a01b28cc856317fc62fed56ec93366a978a28fc
Author:     Paul Jolly <paul@myitcv.io>
AuthorDate: Sat Sep 7 19:49:08 2019 +0100

    ci: run against gopls and x/tools master for when master run via cron (#504)

    To help flush out issues with recent changes in gopls or x/tools that we
    haven't yet picked up, run a daily cron job that tests against @master
    of the two. List the module versions used; do not fail if git status is
    not porcelain.

    Also update the build notification email address to the dev group.
```

Therefore, having a good commit message is important, because it gives others a clear overview of what is included in a given change.

When merging pull requests we use [squash and merge](https://help.github.com/en/articles/about-pull-request-merges#squash-and-merge-your-pull-request-commits). However, we actually require all commits to have been squashed _before_ we merge. The reason being is that this forces the pull request author to write the commit message, rather than relying on the person merging to decide what to say when combining the commit messages from multiple commits.

For a guide on how to squash commits please read:

http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html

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