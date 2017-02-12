Before release
--------------
* Complete Changelog
* Add future branch to CI scripts
* New branch
* Bump version in:
  - `README`
  - `__init__.py`
  - `setup.py`
  - conda build script
  - Sphinx `conf.py`
* Check that the release branch will be tested on CI
* Check that docs have no development notices, especially `changelog.rst`
* Check all the badges in `README` point to the appropriate git branch
* Check that docs badges and URLs point to appropriate version
* Test in https://testpypi.python.org/pypi first

Release
-------
* Push branch to GitHub **and tags**
* Upload sdist and bdist_wheel to PyPI - *this step cannot be undone if the release is removed!*
* Rebuild conda-forge feedstock
* Create GitHub release
* Create Zenodo release
* Send announcement email

After release
-------------
* Backport any meaningful changes
* Bump version (see above)
* Check all the badges in `README` point to `master` git branch