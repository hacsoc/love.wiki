In a perfect world, we'd like this repository to be as close to Yelp/love as we can make it. That makes it easy for us to share changes we make, so that Yelp and others can benefit from them. It also makes it easy for us to benefit from upstream changes by Yelp.

Unfortunately, this is not a perfect world, and so we can't actually share a `master` branch, because we do need to maintain *some* differences from Yelp/love. Our `master` branches are already diverging for at least the following changes:
- Some UI changes like links, which I thought would be useful for users of CWRU love.
- Some backend changes that have to do with how user importing works. (See #1 for more details on how messed up our database is right now).
- Some minor makefile related changes for my own development environment.
- Required changes to `setup.py` and others.

As a result, contributing is not an easy story. In particular, any branch that is based on Yelp/love@master will bring in extra commits and changes that may overwrite our own. Any branch based on hacsoc/love@master will bring in the same sorts of things for Yelp/love (if merged upstream). So the best current solution is:

## Local-Only Changes

If you're certain your change should only affect CWRU Love and has nothing to add upstream, then base it on hacsoc/love@master. Preferably follow the Github workflow, although I occasionally do not.

## Upstream Changes

For changes which might go upstream, the process is a bit more involved. You want to base your branch on Yelp/love@master, and make your changes there. Once the PR is accepted, `git cherry-pick` each individual commit onto `hacsoc/love@master` (or, more accurately, a new branch based on `hacsoc/love@master` which you then PR as well).

## Adding Changes from Upstream

If Yelp comes out with awesome new features we want, we'll have to cherry pick them onto our branch as well.  It's really in our best interest to cherry pick most of the changes they make, since it keeps our fork similar so that diffs still apply well and there are few conflicts.