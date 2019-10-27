This document describes the process in how the extension is developed.

## Release drafts

Before publishing a new version of the extension, we make a release draft for this version, where we note changes. The draft name should be in a semver format. The idea is a release draft is reserved for a future release tag.

This draft will be released automatically if a tag with the same name is pushed to the repository.

## Releases

Publishing is done automatically via GitHub Actions on tag create, however there is still a way to do this process manually.

### GitHub Actions

This is the default way deploys should be carried out.

Ensure that you are on the latest `master` (or patch) branch.

Then run: 

```sh
> yarn run grunt release:<type>
```
where `<type>` is any input valid for [grunt-bump][grunt-bump] normally `major`, `minor`, or `patch`.

This command will do the following actions:
1. Update the extension version in the manifest file.
2. Commit changes, create a new tag for the new version.
3. Push the commit and the tag to upstream.

After the new tag is pushed to upstream, the new version of the extension is published on Chrome Web Store and Addons.Mozilla.org automatically, as well as the draft release of this version is published on GitHub.

The list of supported websites on the extension [website][website] is updated automatically on every release.

### Manual release

This method is not recommended to use.
```sh
> yarn run grunt release:<type>
> yarn run grunt publish:chrome
> yarn run grunt publish:firefox
# (optional, could be done manually)
> yarn run grunt github_release
```
Note that you must have environment variables set up in the `.env` file.

The list of supported websites won't be updated. You should either run `resources` workflow manually, or push the changes on your own.

### Patch releases

Generally, patch releases should contains bugfixes only. As an exception, they could contain a new connector for a popular website.

It's **strongly recommended** to use separate branches to publish patch updates. The format of the branch name follows a semver format; begins with `v` prefix and has `x` instead of patch number, e.g. `v2.12.x`.

If you want to use a commit from `master` in patch version, you can cherry-pick it using `git cherry-pick %commit%` when you're on patch branch.

[grunt-bump]: https://github.com/vojtajina/grunt-bump
[website]: https://web-scrobbler.github.io/