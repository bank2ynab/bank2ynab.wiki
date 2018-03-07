## General steps

We can build releases via GitHub using the following steps.  
We can also build packages - see below.

1. As per our [[BranchingStrategy]], releases are exclusively made from the `master` branch. 
1. Ensure that the `develop` branch is stable.
1. Merge `develop` into `master`.
1. Set the new version number in `master/bank2ynab/__init__.py`. See the correct format in [[VersionNumbers]]!
1. Create a Python PIP package: see [[Build a package|PublishRelease#build-a-package]] below.
1. Navigate to Code > Release > Draft a new release.
1. Enter the version number like `1.0.0`. See the correct format in [[VersionNumbers]]!
1. Give the release a title like `bank2ynab 1.0.0`.
1. Write release notes: what noteworthy changes were made since the last release?
1. Attach the Python PIP package as a "binary" to the release.
1. Publish the release.

## Build a package

_This work is not yet complete!_ See [issue #176](https://github.com/torbengb/bank2ynab/issues/176).

### Why

We are implementing `setup.py` in [issue #176](https://github.com/torbengb/bank2ynab/issues/176). This allows us to:

- separate distribution content from development extras (see also [issue 187](https://github.com/torbengb/bank2ynab/issues/187)).
- create a built package from `master` (see "How" below).
- upload a built package from `master` to [PyPI](https://pypi.python.org/pypi/pip) (see "How" below).
- uploading the package with `python setup.py sdist upload` as [described here](https://the-hitchhikers-guide-to-packaging.readthedocs.io/en/latest/creation.html#uploading-your-distribution-file).

### How

1. The `MANIFEST.in` contains the list of files to include in the package. Be sure to review the contents of each file during the release process! Notably:
   - `__init__.py`: is the version number correct?
   - `setup.py`: are the parameters still correct?
   - `MANIFEST.in`: is the list of files to include complete?

2. Run `python setup.py bdist_wheel`*) to create a _wheel_ distribution. (A wheel is a built package that can be installed without needing to go through the “build” process. Installing wheels is substantially faster for the end user than installing from a source distribution.) You may need to run `sudo pip install wheel` first.
   - *) Note: For ease of use, the repo contains a Linux shell script `build.sh` that performs steps 2+3.

3. Upload to test PyPI by running `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`*). We have an account named `bank2ynab_username`. The password is not stored on GitHub. 
   - Omit `--repository-url https://test.pypi.org/legacy/` to upload to production PyPI instead.

1. Wait 2 minutes for PyPI to be updated with the uploaded package. 

1. Check that the project was uploaded by going to https://test.pypi.org/project/bank2ynab/#history. (Omit `test.` to see production PyPI.)

1. Before installing the new package, first remove any existing pip installation of the program: `sudo -H pip uninstall -y bank2ynab`.

1. Install the new package from test PyPI: `sudo -H pip install --no-cache-dir --index-url https://test.pypi.org/simple/ bank2ynab`
   - Omit `--index-url https://test.pypi.org/simple/` for production.

1. Run the package as a stand-alone program to ensure that it works: `bank2ynab`

1. If all of the above succeeds, then repeat steps 3..8 with production PyPI.
   - Note: The build script mentioned above only works for test, not for production. This is intentional; production uploads should not be made accidentally (prod PyPI has a different password, anyway).

([source](https://packaging.python.org/tutorials/distributing-packages/#uploading-your-project-to-pypi))

**Note:** Although [it is possible](https://stackoverflow.com/questions/47915527/how-to-do-i-delete-edit-a-package-and-its-release-file-list-in-test-pypi-org/49152064#49152064) to remove packages from PyPI, it [should not be done](https://doughellmann.com/blog/2016/02/25/so-youve-released-a-broken-package-to-pypi-what-do-you-do-now/) because it's generally not the right solution. 