We follow a reasonably close approximation of [the GitFlow branching model](http://nvie.com/posts/a-successful-git-branching-model/):

1. The default branch is `develop`.
   - Development *may* be done directly in this branch.
     - We realize that we might break the mainline by doing this. It's easy, we're lazy. We accept this risk.
   - Feature development may branch off from here, and must merge back to here.
   - Bugfix development may branch off from here, and must merge back to here.
1. We don't use a `release` branch (to stabilize the code) because our code is small.
   - A stable `development` may be merged into `master`.
     - "Stable" means [Travis](https://travis-ci.org/torbengb/bank2ynab/branches) is happy: the build must be passing.
     - We realize that "stable" is subjective as long as our automated testing isn't complete. We accept this risk.
1. The release branch is `master`.
   - No development in `master`!
   - Hotfix development **must** branch off from here, and **must** merge back to here and to `develop` after successful [testing](https://github.com/torbengb/bank2ynab/wiki/Testing).
   - [Releases](https://github.com/torbengb/bank2ynab/wiki/PublishRelease) are exclusively made from this branch.
   - Releases are made by creating a new [version tag](https://github.com/torbengb/bank2ynab/wiki/VersionNumbers).
