Before release
--------------
* Bump version in:
  - `README`
  - `__init__.py`
  - `setup.py`
  - CI scripts
  - conda build script
  - Sphinx `conf.py`
* Check that the release branch will be tested on CI
* Check that docs have no development notices, especially `changelog.rst`
* Check all the badges in `README` point to the appropriate git branch
* Check that the conda build script works
* Test in https://testpypi.python.org/pypi first

Release
-------
* Create sdist
* Register on PyPI
* Upload sdist to PyPI - *this step cannot be undone if the release is removed!*
* Update docs
* Upload conda packages
* Create GitHub release
* Create Zenodo release

After release
-------------
* Backport any meaningful changes
* Bump version (see above)
* Check all the badges in `README` point to `master` git branch