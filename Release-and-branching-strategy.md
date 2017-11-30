## Release naming

Follow the GitHub Help [Creating Releases](https://help.github.com/articles/creating-releases/) resource.

Create the release off the Master branch unless releasing a pre-release (alpha/beta).

We use [semantic versioning](http://semver.org/) following this format:
1.17.0 (Major.Sprint.Patch)

## Branching strategy

The GWELLS team uses 2 main branches, `developer` and `master`, based on ‘[A successful git branching model](http://nvie.com/posts/a-successful-git-branching-model/)’.

Forked repositories can use other branches (such as feature branches) as required. Features are then merged through a pull request to the Developer branch in the GWELLS repository. When a release is planned, the Developer branch is merged into the Master branch.

The Master branch is a replication of production. Do not merge features into this branch. Patches and critical bug fixes should be made on the master branch and pulled into the developer branch.
![ ](https://raw.githubusercontent.com/cwevans/TrelloToTables/master/branching%20strategy.gif)

