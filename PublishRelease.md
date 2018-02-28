## General steps

We can build releases via GitHub using the following steps.  
We can also build packages - see below.

1. As per our [[BranchingStrategy]], releases are exclusively made from the `master` branch. 
1. Ensure that the `develop` branch is stable.
1. Merge `develop` into `master`.
1. Set the new version number in `master/bank2ynab/__init__.py`. See the correct format in [[VersionNumbers]]!
1. Create a Python PIP package. ([This is still work in progress!](https://github.com/torbengb/bank2ynab/issues/176))
1. Navigate to Code > Release > Draft a new release.
1. Enter the version number like `v1.0.0`. See the correct format in [[VersionNumbers]]!
1. Give the release a title like `bank2ynab v1.0.0`.
1. Write release notes: what noteworthy changes were made since the last release?
1. Attach the Python PIP package as a "binary" to the release.
1. Publish the release.

## Build a package

We are implementing `setup.py` in [issue #180](https://github.com/torbengb/bank2ynab/issues/180). This work is not yet complete.

This allows us to:

- create a distribution package from `master` by checking out that branch and then executing `python setup.py sdist` as [described here](https://the-hitchhikers-guide-to-packaging.readthedocs.io/en/latest/creation.html#creating-your-distribution-file).
- uploading the package with `python setup.py sdist upload` as [described here](https://the-hitchhikers-guide-to-packaging.readthedocs.io/en/latest/creation.html#uploading-your-distribution-file).