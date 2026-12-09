# Branch workflow

- `origin` is `sdangit/orrery`; `upstream` is `TerjeRu/orrery`.
- Keep `main` identical to `upstream/main`; never commit fork-specific work there.
- `macos` is the default integration branch and includes upstream plus our changes.
- For feature work, branch from current `origin/macos`. After testing, merge the
  feature locally into `macos` and push `macos` directly to `origin`. Small changes
  can be committed directly on an up-to-date `macos`. Skip GitHub pull requests.
- Resolve upstream conflicts by merging `origin/main` into `macos`, testing the
  resolution, and pushing the merge commit. This preserves upstream ancestry.
- See `CONTRIBUTING.md` and `.github/workflows/sync-upstream.yml` for sync details.
