## Set the new version number

In practical terms, the version number is maintained in the file `bank2ynab/__init__.py`. See our guideline on [[VersionNumbers]], too!  

## Build a package

We've implemented [`setup.py`](https://github.com/kennethreitz/setup.py). This allows us to:

- create a distribution package from `master` by checking out that branch and then executing `python setup.py sdist` as [described here](https://the-hitchhikers-guide-to-packaging.readthedocs.io/en/latest/creation.html#creating-your-distribution-file).
- uploading the package with `python setup.py sdist upload` as [described here](https://the-hitchhikers-guide-to-packaging.readthedocs.io/en/latest/creation.html#uploading-your-distribution-file).
- as [described here]().
