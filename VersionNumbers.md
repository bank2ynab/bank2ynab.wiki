I was looking for a useful guideline on when the version number ought to be increased. [A practical take on GitFlow and Semantic Versioning](https://www.fredonism.com/a-practical-take-on-gitflow-and-semantic-versioning) gives us a simple ruleset for this. This page is a mashup of those, plus [the Python Packaging guidelines](https://packaging.python.org/tutorials/distributing-packages/#standards-compliance-for-interoperability), plus our own thoughts:

1. Our version numbers (and Git tags) are named in the pattern of `1.2.3.suffix`:
   - No, we don't use the `v` prefix. PyPI does not allow it.
   - We use [semantic versioning](https://semver.org/), so the numbering is `major.minor.patch`.
     - major increment means backwards-**incompatible** changes.
     - minor increment means backwards-**compatible** changes.
     - patch increment means **only bugfixes** and **no** functional changes.
   - There is no suffix in `master`. The suffix is only used in development. A suffixed version number indicates the source version of the branch. The suffix should be in the format of `.devYYYYMMDDhhmm` in order to satisfy PyPI's requirements of incremental numbering and no hyphens.
1. We bump the version **in the `master` branch only.** 
1. We bump the version in the `master` branch **after merging** from `develop` or from a hotfix branch.
1. We publish the new release [[like this|PublishRelease]].
1. After release, we merge the version back into `develop` to make sure that the develop branch is in sync with the latest release or hotfix.
1. We ensure that each versioning tag is unique in the repo.
1. We store the version number in the root `__init__.py` file.