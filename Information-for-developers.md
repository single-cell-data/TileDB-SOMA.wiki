# Starter info

* [R tutorial notebook](https://cloud.tiledb.com/notebooks/details/tiledb-genomics-dev/056c72cd-3d8d-4e1e-b5bc-92529b224386/preview)
* [Python tutorial notebook](https://cloud.tiledb.com/notebooks/details/tiledb-genomics-dev/b7d78def-da33-483b-8c53-dce8aa8199a0/preview)

# Spec

* [Original spec](https://github.com/single-cell-data/TileDB-SOMA/blob/main-old/spec/specification.md)
* [Updated spec](https://github.com/single-cell-data/SOMA/blob/main/abstract_specification.md) 

<!--
# Docs

* [Python API](https://tiledb-inc-tiledb-soma.readthedocs-hosted.com/en/latest/python-api.html), [R API](https://single-cell-data.github.io/TileDB-SOMA/)
* [Readthedocs project page](https://readthedocs.com/projects/tiledb-inc-tiledb-soma/), [Readthedocs build page](https://readthedocs.com/projects/tiledb-inc-tiledb-soma/builds/)
* Python examples on GitBook, R examples on GitBook — WIP
-->

# PRs

* OK to branch from [https://github.com/single-cell-data/TileDB-SOMA](https://github.com/single-cell-data/TileDB-SOMA) -- no need to fork-and-branch (although you can if you like)
* Follow the PR template
* Pro-tip: `alias pav='python -m pre_commit run -a -v'` before submitting the PR, to catch CI issues before they reach GitHub

# Branches and releases

See https://github.com/single-cell-data/TileDB-SOMA/wiki/Branches-and-releases.

# Top-level namespacing

* Items in the top-level namespace should include things we expect a user to instantiate themselves or call directly
* Exception: helper packages such as `tiledbsoma.io`
* Anything storage-dependent should include the storage engine as a prefix or submodule: e.g. `soma.tiledb_foo()`
  * For Python: prefix or submodule
  * For R: use a prefix since there are no submodules in R

# Sandbox setup

* Python: https://github.com/single-cell-data/TileDB-SOMA/blob/main/apis/python/README.md
* R: https://github.com/single-cell-data/TileDB-SOMA/blob/main/apis/r/README.md
* C++: https://github.com/single-cell-data/TileDB-SOMA/blob/main/libtiledbsoma/README.md

# Automated QA

* These run in CI, so you can run them locally (in `apis/python`) before putting up a PR: `black`, `isort`, `flake8`, `mypy`, `python -m pytest tests`
* See also #193 for an opt-in way to use pre-commit hooks, if you prefer

# Coding and code review

* 1 reviewer suffices unless stated otherwise, unless explicitly:
  * If the author wants more than one approval, they should @-tag the people they need
  * If the one accepting reviewer says "LGTM, but I lack enough context on ____ to be sure" they should say so (and, ideally and if possible, @-tag someone who they think would be a good second approver)
* Squash-and-merge is preferred

# Doc work and sandbox previews

* As tracked on [issue 1041](https://github.com/single-cell-data/TileDB-SOMA/issues/1041), we will be transitioning content rendering to Quarto. Meanwhile, though, we can check rendering using `sphinx` (for Python) and `pkgdown` (for R).
* `sphinx` instructions:
  * `cd` to the repo base (not `apis/python`)
  * It won't pick up editable installs. Therefore after each sandbox edit you must do `pip uninstall -y tiledbsoma && pip install apis/python`
  * Run `doc/sandbox-gen.sh`
  * Open `doc/html/index.html`
  * Iterate
* `pkgdown` instructions:
  * `cd` to `apis/r` (not the repo base)
  * `R CMD INSTALL --no-byte-compile --no-test-load --no-docs --no-html .`
  * Within R: `pkgdown::build_site()`
  * Open `docs/index.html`
  * Iterate