This process is convoluted, but you end up with a single commit with everything related to the release.

Remember to adjust the line below to be `npm version major|minor|patch` according to the situation!

All of the "naming things" problems follow the same conventions of `npm version`.

In the `master` branch:

* Update the changelog
  * Run `changelog-maker --simple`
  * add the output to the front of `CHANGELOG.md`
  * Delete the git author fields
  * Add any special notes/copy edits now
* `npm version minor --no-git-tag-version --force` To bump the version number using a tool instead of relying on filthy humans
* `git commit -am $(cat package.json | jq -r .version)` Add the changelog and any other changes you made to the commit
* `git tag v$(cat package.json | jq -r .version)` Add the version commit
* `npm publish` Send the package to NPM
* `git push origin master --tags` Send HEAD and tags to GitHub
* `chandler push` Copies the changelog to [GitHub releases](https://github.com/CondeNast/launch-vehicle-fbm/releases)

## Why so complicated?

1. everything related to the release is in **one** commit
2. that commit is in `master` (not in a branch that's then brought in with a merge commit)
3. the commit is tagged, so the tag shows up in git log to give developers more context