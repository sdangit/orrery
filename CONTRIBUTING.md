# Fork workflow

This fork tracks [TerjeRu/orrery](https://github.com/TerjeRu/orrery).

`main` mirrors `upstream/main`. Fork development goes into `macos`, the default branch.
For a small change, commit and test on an up-to-date `macos` and push it directly.
For feature work, start a branch from the current remote tip.

```sh
git fetch origin
git switch -c feat/my-change origin/macos
```

After committing and testing the feature, merge it locally and push the result.

```sh
git fetch origin
git switch macos
git merge --ff-only origin/macos
git merge feat/my-change
# Run the relevant checks on the merged tree.
git push origin macos
```

If another push lands first, fetch and merge the new `origin/macos`, rerun the
relevant checks, and retry the push.

## Upstream synchronization

The **Sync upstream** GitHub Actions workflow runs hourly, on pushes to `macos`,
and manually from the Actions tab. GitHub may delay scheduled runs or disable
scheduled workflows after prolonged repository inactivity.

It fast-forwards `main` to `upstream/main`, then merges `main` into `macos`.
It never force-pushes. If `main` has diverged, a merge conflicts, or another push
wins a race, the run fails without overwriting remote changes. For an upstream merge conflict, resolve it locally from the current `macos` tip.

```sh
git fetch origin
git switch macos
git merge --ff-only origin/macos
git merge origin/main
# Resolve conflicts, stage the resolved files, and finish the merge with git commit.
# Test the merged tree.
git push origin macos
```

The merge commit preserves upstream ancestry. Pushing `macos` triggers the sync
workflow again.

For a new clone, add the upstream remote if needed:

```sh
git remote add upstream https://github.com/TerjeRu/orrery.git
```
