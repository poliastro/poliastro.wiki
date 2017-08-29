Before release
--------------
* Complete Changelog
* Add future branch to CI scripts
* New branch
* Bump version in:
  - `README.rst`
  - `__init__.py`
  - Sphinx `conf.py`
* Check that the release branch will be tested on CI
* Check that docs have no development notices, especially `changelog.rst`
* Check all the badges in `README` point to the appropriate git branch
* Check that docs badges and URLs point to appropriate version
* Generate sdist and bdist_wheel
* `twine upload dist/* --repository-url https://test.pypi.org/legacy/`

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
* Backport any meaningful changes (see https://docs.scipy.org/doc/numpy-1.13.0/dev/gitwash/development_workflow.html#backporting)
* Bump version (see above)
* Check all the badges in `README` point to `master` git branch