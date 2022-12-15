This is temporary documentation for publishing PyPI packages after [#605](https://github.com/single-cell-data/TileDB-SOMA/wiki#branches-and-releases); to be merged into [Home](https://github.com/single-cell-data/TileDB-SOMA/wiki) once finalized.

1. Tag the desired commit, e.g. `git tag v0.2.0 && git push origin --tags` (note the `v` preceding the version number, which is required)
2. If the [py-packaging workflow](https://github.com/single-cell-data/TileDB-SOMA/actions/workflows/py-packaging.yaml) doesn't trigger automatically, click "Run workflow" on that page and select the new tag.
3. Wait for the py-packaging workflow to complete (takes 30-45 minutes)
