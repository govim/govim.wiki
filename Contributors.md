Contributions are very much welcome in the form of:

* feedback
* issues
* pull requests

See [`govim` tests](https://github.com/govim/govim/wiki/govim-tests) for details on how the modules in this repository
are tested.

# Mailing list

[`govim-dev`](https://groups.google.com/forum/#!forum/govim-dev) is a development list for `govim`. Please feel free to join this list.

# Issue gardening

* We use [labels](https://github.com/govim/govim/labels) to categorise issues
* We use two [milestones](https://github.com/govim/govim/milestones) to schedule work on issues: `Next` and `Unplanned`. `Next` indicates something is being looked at (soon), `Unplanned` is everything else

# Pull request contributions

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

### Example contribution

So let's walk through an example.

Let's assume we are the GitHub user `govimgopher` and we want to contribute to the `govim` project. We start by forking the `govim` repository via the GitHub website:

![fork](https://user-images.githubusercontent.com/3374574/64620969-c30a2a80-d3dc-11e9-917f-b80a014b68d8.png)

Then we clone the `govim` repository:

```
$ git clone https://github.com/govim/govim
$ cd govim
```

At this point we want to configure this repository so that all branches are [automatically setup for rebase](https://git-scm.com/docs/git-config#Documentation/git-config.txt-branchautoSetupRebase):

```
$ git config branch.autosetuprebase always
```

Now we want to add our fork as another [remote](https://git-scm.com/docs/git-remote):

```
$ git remote add govimgopher https://github.com/govimgopher/govim
```

Now we have two remotes: `origin`, which is the main `govim` repository, and `govimgopher` which is our fork:

```
$ git remote -v
govimgopher     https://github.com/govimgopher/govim (fetch)
govimgopher     https://github.com/govimgopher/govim (push)
origin  https://github.com/govim/govim (fetch)
origin  https://github.com/govim/govim (push)
```

Now we're ready to contribute our first change. We create a branch `b1` that tracks `origin/master` (that is the `master` branch of the main `govim` repository):

```
$ git checkout -b b1 origin/master
```

We now go ahead and make our changes, creating commits as we go. We push changes using:

```
$ git push govimgopher
```

If at any point we want to update our branch to become "current" with changes that have been merged into `origin/master` we simply:

```
$ git pull
```

You might be required to resolve conflicts as part of this. Follow the instructions the `git` commands give you in this case.

Let's assume our pull request is close to complete, all requested changes/suggestions have been made. We now need to squash the commits and create a usable commit message. For this we use:

```
$ git rebase -i
```

When the rebase is complete you will need to force push if you have previously pushed:

```
$ git push —-force-with-lease govimgopher
```

For a more detailed guide on how to squash commits please read:

http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html

# Developing `govim` locally

When developing `govim` locally it's often helpful to be able to fire up Vim using that development version. 

If you are using either `vim-plug` or Vundle to [load the `govim` plugin](https://github.com/govim/govim/blob/master/README.md#govim---go-development-plugin-for-vim8), the simplest way to load a development version of `govim` is to do something like this in your `.vimrc` (`vim-plug` example):

```
if $GOVIM_DEV == "true"
    Plug 'govim/govim', {'dir': '/path/to/dev/govim'}
else
    Plug 'govim/govim'
endif
```

Then load Vim via:

```
GOVIM_DEV=true GOVIM_ALWAYS_INSTALL=true vi
```

Note the use of `GOVIM_ALWAYS_INSTALL=true` to force the plugin to re-install `govim` and `gopls`.

Setting `GOVIM_LOGFILE_TMPL=%v` is also a simple way of having `govim`, `gopls` and Vim log to a predetermined log file (although be careful, all instances subject to this environment variable will try to write to this file which is probably not what you want). Therefore with the following:

```
GOVIM_LOGFILE_TMPL=%v GOVIM_DEV=true GOVIM_ALWAYS_INSTALL=true vi
```

you will:

* load a development version of `govim` (which also allows a custom version of `gopls`)
* have `govim` log to `$TMPDIR/govim.log`, `gopls` log to `$TMPDIR/gopls.log` and Vim log to `vim_channel.log`

Alternatively (and this may be your only option if you are loading `govim` via Vim8 packages or Pathogen), you can see `GOVIM_RUNCMD` to something like:

```
export GOVIM_RUNCMD="$(which govim) $(which gopls)"
```

and this will use the `govim` and `gopls` from your `PATH`. This obviously requires you to re-install `govim` and `gopls` each time (rather than relying on the plugin script to do it for you).

