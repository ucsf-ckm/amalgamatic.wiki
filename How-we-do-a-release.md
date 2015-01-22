## TL;DR:

* Make sure any issues that are still open are not associated with the current milestone
* Mark the current milestone as closed
* Run `mdchangelog --no-prologue --no-orphan-issues --overwrite` from the root of your project **on the master branch** and commit the new CHANGELOG.md
* Run `npm version [major|minor|patch]` to increment the version in your package.json and automatically create a new commit and tag (make sure the new version matches the milestone you just closed)
* Run `git push origin master --tags`
* Run `npm publish`

## Some details

There must always be a milestone representing the next version to be released. 

Assumed the next version will be a patch release (so if 6.7.0 is released, the new milestone created will be "6.7.1"). If it's determined later that the new version should be a major or minor, edit the milestone's title and the paper trail is maintained. 

When a version is released, mark the milestone as closed and make a new milestone for the next version (e.g. "6.7.2").

* Every change in functionality or bug fix must have an issue associated with it, and the commit related to the issue should mention the issue number (for example, put "for #35" or "closes #35" in your commit message). 

Those issues must also be associated with the milestone representing the next release.

Along with being documented in GitHub issues, this also allows us to use the tool mdchangelog to automatically create and maintain a CHANGELOG.md.

So the release process checklist goes like this:

* Make sure any issues that are still open are not associated with the current milestone
* Mark the current milestone as closed
* Run `mdchangelog --no-prologue --no-orphan-issues --overwrite` from the root of your project **on the master branch** and commit the new CHANGELOG.md
* Run `npm version [major|minor|patch]` to increment the version in your package.json and automatically create a new commit and tag (make sure the new version matches the milestone you just closed)
* Run `git push origin master --tags`
* Run `npm publish`
* Create a new milestone representing the next version to be released (increment the patch level)

If this process is followed it means that every single version of the package that is ever released has both a milestone and a tag associated with it, so going back to retrieve specific versions or seeing what changed for a version is extremely simple.

(Modified from @nlf and the hapijs project.)
