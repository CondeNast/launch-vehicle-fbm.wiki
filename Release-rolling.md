This process is convoluted, but you end up with a single commit with everything related to the release.

In the `master` branch:

* Update the changelog
  * Run `changelog-maker`
  * add the output to the front of `CHANGELOG.md`
  * Delete the git author fields
  * Add any special notes/copy edits now
* `npm version minor --no-git-tag-version --force` To bump the version number
* `git commit -am $(cat package.json | jq -r .version)` Add the changelog and any other changes you made to the commit
* `git tag v$(cat package.json | jq -r .version)` Add the version commit
* `npm publish` Send the package to NPM
* `git push origin master --tags` Send HEAD and tags to GitHub
* `chandler push` Copies the changelog to [GitHub releases](https://github.com/CondeNast/launch-vehicle-fbm/releases)