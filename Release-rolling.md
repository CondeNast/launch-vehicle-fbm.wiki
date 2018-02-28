This process is convoluted, but you end up with a single commit with everything related to the release.

1. `git checkout master` Make sure you're in the `master` branch
2. `git pull` Make sure you're at the head of `master`
3. Update the changelog
   1. Run `changelog-maker --simple`
   2. add the output to the front of `CHANGELOG.md`
   3. Delete the git author fields
   4. Add any special notes/copy edits now
4. ~~`npm version minor --no-git-tag-version --force`~~ To bump the version number
5. Edit `package.json` To bump the version number. `npm version` still relies on humans to determine if it's a patch/minor/etc so might as well edit it than go through all the options
6. `git commit -am $(cat package.json | jq -r .version)` Add the changelog and any other changes you made to the commit
7. `git tag v$(cat package.json | jq -r .version)` Add the version commit
8. `npm publish` Send the package to NPM
9. `git push origin master --tags` Send HEAD and tags to GitHub
10. `chandler push` Copies the changelog to [GitHub releases](https://github.com/CondeNast/launch-vehicle-fbm/releases)

### Prereleases

Make sure to do `npm publish --tag next`, otherwise, NPM will treat your prerelease as the latest stable version. You will never need a npm tag other than `latest` and maybe `next`.

## Why so complicated?

1. everything related to the release is in **one** commit
2. that commit is in `master` (no release branches, no git-flow `develop`)
3. the commit is tagged, so the tag shows up in `git log` to give more context

## Dev/snapshot versions?

Only change versions when you do a release. Dev versions cause more problems than they solve:

* Maintainer has to guess if the next version is a pre-major or pre-minor
* Creates git commits that don't do anything
* Creates merge conflicts