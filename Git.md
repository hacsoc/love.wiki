In a perfect world, we'd like this repository to be as close to `Yelp/love` as we can make it. That makes it easy for us to share changes we make, so that Yelp and others can benefit from them. It also makes it easy for us to benefit from upstream changes by Yelp.

Unfortunately, this is not a perfect world, and so we can't actually share a `master` branch, because we do need to maintain *some* differences from `Yelp/love`. Our `master` branches are already diverging for at least the following changes:
- Some UI changes like links, which I thought would be useful for users of CWRU love.
- Some backend changes that have to do with how user importing works.
- Some YAML changes (e.g. `departments.yaml`, version numbers, etc).

As a result, contributing is not an easy story. In particular, any branch that is based on `Yelp/love@master` will bring in extra commits and changes that may overwrite our own. Any branch based on `hacsoc/love@master` will cause the same problems for `Yelp/love`. So here is the approach we're using to stay up-to-date with `Yelp/love`.

## Recommended Repository Setup

You ought to have two remotes (three if you don't have push access to `hacsoc/love`)

- `origin` pointing to your fork, if you don't have push access to `hacsoc/love`
- `hacsoc` pointing to `git@github.com:hacsoc/love.git`
- `yelp` pointing to `git@github.com:Yelp/love.git`

All git commands in this article will assume you have this setup.

## Local-Only Changes

If you're certain your change should only affect CWRU Love and has nothing to add upstream, then base it on `hacsoc/love@master`. From now on, all changes should have a PR, and should be approved by a member with write access. You can approve your own PR if you have write access and it's time sensitive, but try to get outside approval.

    $ git fetch --all
    $ git checkout -b your-feature-branch hacsoc/master
    # development ...
    $ git push -u origin your-feature-branch
    # do PR

*Note that if you have push access, you can push to `hacsoc` instead of `origin`.*

I prefer the "rebase and merge" style, because it eliminates merge commits and frequently makes the history more linear and logical (since master is constantly fast-forwarded).

## Upstream Changes

For changes which might go upstream, the process is a bit more involved. You want to base your branch on Yelp/love@master, and make your changes there. Once the PR is accepted, `git cherry-pick` each individual commit onto `hacsoc/love@master` (or, more accurately, a new branch based on `hacsoc/love@master` which you then PR as well).

    $ git fetch --all
    $ git checkout -b your-feature-branch yelp/master
    # development
    $ git push -u origin your-feature-branch
    # do PR

*Again, note that you can push to `hacsoc` if you have access.*

Once the PR is accepted, this only gets your changes merged into upstream. From there we need to get them into our own repo.  That is the following step.

## Adding Changes from Upstream

If upstream has new features (contributed by Yelp, us, or others) that we want, we have to "cherry-pick" the commits onto our own branch. Even when adding upstream changes, PRs are still required (although you can condense them into one PR if the change represents several upstream PRs that were all merged).

    $ git fetch --all
    $ git checkout -b your-feature-branch hacsoc/master
    $ git cherry-pick SHA  # do this for each commit (excluding merge commits) we want
    $ git push -u origin your-feature-branch
    # do PR

*Again, you can push to `hacsoc` if you have access.*