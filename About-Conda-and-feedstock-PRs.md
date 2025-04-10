# Why Conda

Here's what we need to do with Conda for TileDB-SOMA, and when, and why:

* Day-in day-out software development is merged to `main` in the [TileDB-SOMA repo](https://github.com/single-cell-data/TileDB-SOMA)
  * This includes application-level changes
  * This also includes dependency changes in `apis/python/setup.py` and `apis/r/DESCRIPTION`
* Periodically we do tagged releases. These produce artifacts in mutiple places:
  * [GitHub release tag](https://github.com/single-cell-data/TileDB-SOMA/releases) -- release notes and a `.tgz` file
  * [PyPI binaries for Python](https://pypi.org/project/tiledbsoma/#history) -- auto-triggered by the GitHub release tag: config [here](https://github.com/single-cell-data/TileDB-SOMA/blob/main/.github/workflows/python-packaging.yml), runs [here](https://github.com/single-cell-data/TileDB-SOMA/actions/workflows/python-packaging.yml)
  * [r-universe binaries](https://tiledb-inc.r-universe.dev/tiledbsoma) for R -- [auto-triggered](https://github.com/r-universe/tiledb-inc) by the GitHub release tag
  * Conda binaries for Python, R, and C++, via three feedstock repos/branches
    * PRs merged to [TileDB-Inc/tiledbsoma-feedstock](TileDB-Inc/tiledbsoma-feedstock) `main` and `py39cloud` branches result in Anaconda artifacts for [Python](https://anaconda.org/tiledb/tiledbsoma-py/files), [R](https://anaconda.org/tiledb/r-tiledbsoma/files), and [C++](https://anaconda.org/tiledb/libtiledbsoma/files)
    * PRs merged to the open-source repo [conda-forge/tiledbsoma-feedstock](https://github.com/conda-forge/tiledbsoma-feedstock) result in Anaconda artifacts for [Python](https://anaconda.org/conda-forge/tiledbsoma-py)

Complicating factors:

* It can happen that we make the GitHub release tag (say version 1.2.3), and PyPI and r-universe
  artifacts propagate fine, but then, the Conda feedstock PR fails. Then we need to make code
  changes and make a 1.2.4 and re-do the GitHub release tag, etc. -- so, we want to be able to check, before making the GitHub tag, that the Conda feedstock PR _will_ succeed
* Another complication is that the Conda feedstock needs to [restate all the package dependencies](https://github.com/TileDB-Inc/tiledbsoma-feedstock/blob/main/recipe/meta.yaml)
  * Maybe we depend on package `X` version 3.4.5
  * Maybe `X` has artifacts for version 3.4.5 at PyPI or r-universe
  * But maybe there are no Conda arifacts for package `X` at all, or maybe they're out of date --- maybe only for 3.2.0 of package `X` is available at Anaconda, for example
  * Here too we want to be able to find these issues _before_ creating the GitHub release tag

To avoid these failures we do _Conda feedstock pre-check PRs_ before making the GitHub release tag:

* This is a PR we put up on the above repo/branches, waiting for green Azure CI
* We point this at a Git hash on our repo
* We iterate on any CI failures, including dependency updates, to get the pre-check CI green
* Once CI is green we close those PRs without merging, then move forward with the rest of the process --- including the real feedstock PRs which will produce Anaconda artifacts for the release

# Setting up Conda

If you're a regular Conda user, go ahead and do what you know how to do.

For the rest of us ... here is some advice.

## Initial install

First, download and install Anaconda or Miniconda (your choice) from the web, for your platform.

## Shell opt-in

Optional: by default, these installers tend to update your `~/.bashrc` and you'll see `(base)` preprended
to your Bash prompt when you open a new terminal window. If you like this -- great!  If you don't -- you can
do this:

Look in the `~/.bashrc` and find the lines like

```
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
... contents here vary depending on what version you installed, your platform, etc.
# <<< conda initialize <<<
```

Remove those lines from your `~/.bashrc` and put them in a new file called `~/.set-up-conda`.

Then, go about your non-Conda developer life as always. When you do need to use Conda for PRs such as the
ones we're discussing here, then you can do

```
. ~/.set-up/conda
```

in the terminal window you're using for that PR.

## Install mamba

Mamba is a lot faster than Conda. You will need `conda-smithy` in order to rerender.

```
conda install mamba -n base -c conda-forge
conda install -n root -c conda-forge conda-smithy
```

# Feedstock PRs


For the pre-tag/pre-check PRs and the post-tag/real PRs you need three main categories of modifications:

* Update TileDB-SOMA version information in `recipe/meta.yml`
  * For pre-check we point at a Git hash in the [TileDB-SOMA repo](https://github.com/single-cell-data/TileDB-SOMA)
    * Example PR: [270](https://github.com/TileDB-Inc/tiledbsoma-feedstock/pull/270/files)
  * For real PRs we point at a [GitHub-tagged release](https://github.com/single-cell-data/TileDB-SOMA/releases)
    * Example PR: [272](https://github.com/TileDB-Inc/tiledbsoma-feedstock/pull/272/files)
* Update dependencies/versions in `recipe/meta.yml`
  * Look at `git diff -r name-of-last-release apis/python/setup.py apis/r/DESCRIPTION` and apply those within `recipe/meta.yml`
* Rerender the feedstock to autogenerate files within the feedstock repo
  * `mamba upgrade -c conda-forge conda-smithy -n base`
  * `conda smithy rerender --commit auto`

Source files include the following:

* `recipe/meta.yaml` (see the conda-build docs on [Defining metadata (meta.yaml)](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html))
* `recipe/conda_build_config.yaml` (see conda-build docs on [Build variants](https://docs.conda.io/projects/conda-build/en/latest/resources/variants.html))
* `conda-forge.yml` (see[Configuring conda-forge.yml](https://conda-forge.org/docs/maintainer/conda_forge_yml/))

Iterative process:

* Modify one or more of the above source files
* Rerender as above
* Inspect the generated files (eg `README.md`, YAML files in `.ci_support/`)
  * If it's not configured correctly, return to step one: modify source files
* `git push`
* Look at Azure CI status from your PR on [TileDB-Inc/tiledbsoma-feedstock](TileDB-Inc/tiledbsoma-feedstock)
  * A successful Azure CI run usually takes about 50 minutes
  * If needed to get CI green and the PR reviewed, return to step one: modify source files
  * You may need to add missing dependencies to `recipe/meta.yml`
  * In some cases, we may need to update other packages' feedstocks in order to get the versions we need available from Anaconda

# Artifacts

After you merge your real (not pre-check) feedstock PR, after about an hour for Anaconda CDN propagation,
you should see artifacts for your newly tagged release here:

* https://anaconda.org/tiledb/tiledbsoma-py/files
* https://anaconda.org/tiledb/r-tiledbsoma/files
* https://anaconda.org/tiledb/libtiledbsoma/files

# Other feedstock repos

* Core: https://github.com/conda-forge/tiledb-feedstock
* TileDB-Py: https://github.com/conda-forge/tiledb-py-feedstock
* TileDB-R: https://github.com/conda-forge/r-tiledb-feedstock

A given repo's feedstock PR having green CI is _not_ sufficient.  Check the repo's Commits tab and check for post-merge CI status there --- which may be failing even if the PR merged cleanly.
