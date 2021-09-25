The process in which the extension is published is mostly automated and taken care of by the CI pipelines.

However there are a few things to remember.

## Bump the version

Ensure that the version within the `package.json`, `package-lock.json`, and `manifest.json` correctly contain the new version to be published.

We follow the semantic versioning schema. e.g. `2.45.1`

## Release

Create the release draft via the GitHub UI making sure that the release title and tag are set to the same version, except prefixing the version with a v. e.g. `v2.45.1`

The contents of the release note should include what was changed, updated, and fixed.

Once you are ready, click release.