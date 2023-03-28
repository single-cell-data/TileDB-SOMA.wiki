This is temporary documentation for publishing PyPI packages after [#605](https://github.com/single-cell-data/TileDB-SOMA/pull/605); to be merged into [the main wiki](https://github.com/single-cell-data/TileDB-SOMA/wiki) once finalized.

**Note: these notes need to be updated to accommodate validation in Conda. Stay tuned!**

1. Tag the desired commit, e.g. `git tag 0.5.0a2 && git push origin --tags` (notice there is no `v` preceding the version number) -- or use [_Draft a new release_](https://github.com/single-cell-data/TileDB-SOMA/releases) in the GitHub UI. Be sure to mark as pre-release, and also, not latest release until wheels are uploaded (below).
2. If the [python-packaging workflow](https://github.com/single-cell-data/TileDB-SOMA/actions/workflows/python-packaging.yml) doesn't trigger automatically, click "Run workflow" on that page and select the new tag.
3. Wait 30-45 minutes for the python-packaging workflow to complete.
4. Open the workflow run page ([example](https://github.com/single-cell-data/TileDB-SOMA/actions/runs/3700742818)) and download the three ZIP files (`sdist.zip`, `wheels-macosx.zip`, `wheels-manylinux2014.zip`).
6. Create and cd into a temp directory, and extract the three ZIP files there.
  * You should have a flat directory with one `.tar.gz` and numerous `.whl` files (the sdist and wheels, respectively), with the expected version number in the filenames.
7. `twine check tiledbsoma-*` and check all PASSED. (See als0 [twine docs](https://twine.readthedocs.io/en/stable/).)
8. `twine upload tiledbsoma-*` and provide your PyPI creds or [API token](https://pypi.org/help/#apitoken).
9. Look over [PyPI releases](https://pypi.org/project/tiledbsoma/0.5.0a2/#history) and sanity test (with the new version number):

```
docker run -e VERSION=0.5.0a2 --rm -it ubuntu:20.04 bash -ec '
  apt-get -qq update && apt-get install -y python3-pip
  pip3 install tiledbsoma==${VERSION}
  python3 -c "import tiledbsoma; print(tiledbsoma.libtiledbsoma.__file__)"'
```
10. On the GitHub release page, now mark the release as not pre-release, and also as latest release.

Once we're comfortable the py-packaging workflow is working reliably, then we can [automate PyPI publication](https://cibuildwheel.readthedocs.io/en/stable/deliver-to-pypi/#automatic-method) from it.