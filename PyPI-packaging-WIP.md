This is temporary documentation for publishing PyPI packages after [#605](https://github.com/single-cell-data/TileDB-SOMA/wiki#branches-and-releases); to be merged into [Home](https://github.com/single-cell-data/TileDB-SOMA/wiki) once finalized.

1. Tag the desired commit, e.g. `git tag v0.5.0a2 && git push origin --tags` (notice the required `v` preceding the version number).
2. If the [py-packaging workflow](https://github.com/single-cell-data/TileDB-SOMA/actions/workflows/py-packaging.yaml) doesn't trigger automatically, click "Run workflow" on that page and select the new tag.
3. Wait 30-45 minutes for the py-packaging workflow to complete.
4. Open the workflow run page ([eg](https://github.com/single-cell-data/TileDB-SOMA/actions/runs/3700742818)) and download the three ZIP files (sdist, wheels-macosx, wheels-manylinux2014).
6. Create and cd into a temp directory, and extract the three ZIP files there.
    * You should have a flat directory with one `.tar.gz` and numerous `.whl` files (the sdist and wheels, respectively), with the expected version number in the filenames.
7. `twine check tiledbsoma-*` and check all PASSED. ([twine docs](https://twine.readthedocs.io/en/stable/))
8. `twine upload tiledbsoma-*` and provide your PyPI creds or [API token](https://pypi.org/help/#apitoken)
9. Look over [PyPI releases](https://pypi.org/project/tiledbsoma/0.5.0a2/#history) and sanity test (with the new version number):

```
docker run -e VERSION=0.5.0a2 --rm -it ubuntu:20.04 bash -ec '
  apt-get -qq update && apt-get install -y python3-pip
  pip3 install tiledbsoma==${VERSION}
  python3 -c "import tiledbsoma; print(tiledbsoma.libtiledbsoma.__file__)"'
```

Once we're comfortable the py-packaging workflow is working reliably, then we can [automate PyPI publication](https://cibuildwheel.readthedocs.io/en/stable/deliver-to-pypi/#automatic-method) from it.