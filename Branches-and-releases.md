## Roles

- TileDB-SOMA is an open-source collaboration between TileDB and CZI
- Most of this checklist, except the Conda and TileDB-Cloud steps, can be done by someone at either company
- Someone at TileDB needs to be involved to complete the Conda and TileDB-Cloud steps

## Deciding

- Post in the common Slack channel that you want to do a release
    - Include a list of the PRs that will be in the release — the GitHub UI lets you auto-generate this list
    - Wait for two people to agree
- Validate the version number and wait for two people to agree
    - We use [semantic versioning](https://semver.org) which is seemingly unambiguous: majors for backward-incompatible changes, minors for new features that are backward-compatible, micros for bugfixes
    - But in reality this is subjective: for example, if something was a bit incomplete before, was its incompleteness a bug being fixed, or is the new bit a new feature?
    - Be sure to also bump the tiledbsoma version at `apis/r/DESCRIPTION`, as this lives outside of GitHub versioning
- Considering the scope of changes in the release, a release candidate (e.g. `i.j.krc0`) might be required if:
    - If new dependencies, end-to-end validation is required
    - If new features are introduced, validation of features is required
    - If there are removals of APIs, validation of downstream software is required
    - If there are deprecations, proper release notes with explanations and replacements outlines is required
    - If a release candidate was created, all validations must be completed and successful to cut the release

## Validating

- CI in the TileDB-SOMA repo is our #1 signal
- Conda CI (below)
- Notebook evaluations
    - At first, manually evaluate them
    - Over time: automate notebook-evaluations in a CI job

## Branch/tag mechanics

- For each minor (`i.j++.0`) make a branch `release-i.j` but don’t make a tag yet
    - If we need to backport bugfixes from `main` later, we’ll be glad we had this
    - Also we’ll need this just below
- Before publishing a particular Git tag somewhere on the branch, put up a PR on the feedstock repo with the SHA of the commit you would be tagging
    - Edit `recipe/meta.yaml` to point at a `git_url` and `git_rev` than `sha` and `url`
    - Example PR: https://github.com/TileDB-Inc/tiledbsoma-feedstock/pull/18
    - Wait for CI on this repo to be green
    - Pro-tip: this `tiledbsoma-feedstock` CI takes about half an hour to run
    - If you need to iterate, do additional commits on the branch
- Publish a git tag and GitHub release, trigger CI to build, and publish PyPI packages.
    - See https://github.com/single-cell-data/TileDB-SOMA/wiki/PyPI-packaging-notes for how to manually upload to PyPI if needed
    - Aside for arm64 (M1/M2) Macs:
        - As noted on https://github.com/single-cell-data/TileDB-SOMA/pull/1385, using GitHub Actions as of mid-2023 the best we can do for MacOS arm64 is to _cross-compile_ for arm64 while actually running on x86_64.
        - This is tracked here: https://github.com/github/roadmap/issues/528 -- TL;DR maybe 2023Q4 GHA will have this available
        - This also means we can _build_ the arm64 wheels in CI but we cannot _smoke-test them_ -- since we do not have arm64 hardware to run the smoke test on
            - Consolation prize:
            - Get the artifacts from the CI job
            - Download and unzip `wheels-macos-arm64.zip`
            - `pip install tiledbsoma-i.j.k-cp311-cp311-macosx_11_0_arm64.whl` (or whatever your OS version)
            - In Python, `import tiledbsoma` and `tiledbsoma.show_package_versions()`
            - Run unit tests via `python -m pytest apis/python/tests`
    - Conda and R (i.e. CRAN) will require manual updating/triggering of updating pipeline.
    - Another feedstock PR but with the final SHA. And this one to actually merge, not just put up as a CI canary like the previous one was
    - Same `recipe/meta.yaml`
    - Pro-tip, this `tiledbsoma-feedstock` CI takes about half an hour to run
    - But update `sha` and `url` this time, with `git_url` and `git_rev` commented back out
    - The `sha256` is computed from `TileDB-SOMA-i.j.k.tar.gz` which can be found at `https://github.com/single-cell-data/TileDB-SOMA/releases/tag/i.j.k`
    - Re-render locally. This will do a `git commit` on your behalf in your local repo: `git push` this.
```
mamba install conda-smithy
cd tiledbsoma-feedstock
conda smithy rerender --commit auto

# or keeping your base env clean
mamba create --yes -n rerender conda-smithy
conda activate conda-smithy
cd tiledbsoma-feedstock
conda smithy rerender --commit auto
```

- Anaconda links:
    - https://anaconda.org/tiledb/libtiledbsoma
    - https://anaconda.org/tiledb/tiledbsoma-py
    - Pro-tip: Empirically we find that it takes well over an hour for artifacts to start to appear. This impacts when PRs on the two TileDB-internal docker-image repops can possibly be expected to start passing.
    - Where you can see more: https://dev.azure.com/TileDB-Inc/CI/_build?definitionId=43
    - Go to https://dev.azure.com/TileDB-Inc/CI/_build and look for `Merge pull request ...`
- Update TileDB-internal docker-image repos
- Notify the TileDB Cloud team in their internal Slack channel that new versions are forthcoming and indicate whether or not the deployment needs to be prioritized for a customer/prospect. 
- Post release notifications in:
    - The cross-company Slack channel
    - The `#release` channel
    - Customer channels