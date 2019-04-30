This document describes the process in how the extension is developed.

## GitHub drafts

After publishing a new version of the extension, we make a release draft for the next one, where we note changes. The name of the draft should be in a semver format. The idea is a release draft is reserved for a future release tag.

This draft will be released automatically if a tag with the same name is pushed to the repository.

## Releases

Publishing is done automatically via Travis CI on tag create, however there is still a way to do this process manually.

### Travis CI

This is the default way deploys should be carried out.

Ensure that you are on master and have the latest master branch checked out.

Then run: 

```sh
> ./node_modules/.bin/grunt release:<type>
```

Where `<type>` is any input valid for [grunt-bump][0] normally `major`, `minor`, or `patch`.

### Manual release

This method is not recommended to use.

### Patch releases

It's strongly recommended to use separate branches to publish patch updates. The format of the branch name follows a semver format; begins with `v` prefix and has `x` instead of patch number, e.g. `v2.12.x`.

If you want to use a commit from `master` in patch version, you can cherry-pick it using `git cherry-pick %commit%` when you're on patch branch.

[0]: https://github.com/vojtajina/grunt-bump
[1]: https://semver.org/