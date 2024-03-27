Release instructions are at https://github.com/single-cell-data/TileDB-SOMA/wiki/Branches-and-releases.

Here we list steps to be done manually if for some reason the CI job which publishes to PyPI fails, and wheel artifacts need to be re-run manually.

1. If the [python-packaging workflow](https://github.com/single-cell-data/TileDB-SOMA/actions/workflows/python-packaging.yml) doesn't trigger automatically, click "Run workflow" on that page and select the new tag.
1. Wait 30-45 minutes for the python-packaging workflow to complete.
1. Open the workflow run page ([example](https://github.com/single-cell-data/TileDB-SOMA/actions/runs/3700742818)) and download the three ZIP files (`sdist.zip`, `wheels-macosx.zip`, `wheels-manylinux2014.zip`).
1. Create and cd into a temp directory, and extract the three ZIP files there. You should have a flat directory with one `.tar.gz` and numerous `.whl` files (the sdist and wheels, respectively), with the expected version number in the filenames.
1. `twine check tiledbsoma-*` and check all PASSED. (See als0 [twine docs](https://twine.readthedocs.io/en/stable/).)
1. `twine upload tiledbsoma-*` and provide your PyPI creds or [API token](https://pypi.org/help/#apitoken).
1. Look over [PyPI releases](https://pypi.org/project/tiledbsoma/0.5.0a2/#history) and sanity test (with the new version number):

```
docker run -e VERSION=0.5.0a2 --rm -it ubuntu:20.04 bash -ec '
  apt-get -qq update && apt-get install -y python3-pip
  pip3 install tiledbsoma==${VERSION}
  python3 -c "import tiledbsoma; print(tiledbsoma.libtiledbsoma.__file__)"'
```

See also [Debugging wheel-build issues](https://github.com/single-cell-data/TileDB-SOMA/wiki/Debugging-wheel%E2%80%90build-issues).