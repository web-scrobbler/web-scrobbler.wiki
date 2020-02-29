## Download builds via GitHub Actions

Builds are automatically uploaded as workflow artifacts on each push. If you are familiar with GitHub Actions, you can download artifacts of **Build** workflow. Otherwise, follow the instruction below to download builds.

1. Open the [Actions][Actions] tab.
2. You can see a list of runs of each workflow. Each run of **Build** workflow contains builds attached you can download and use. Workflows executed against `master` branch are more stable; workflows executed against other branches are often experimental. Select the target workflow run to download attached builds; if you doubt, you can choose the latest entry from [this list][BuildMasterOnly].

![Imgur](https://i.imgur.com/Jqkrx0T.png)

3. Download an artifact built for a browser you use (Chrome or Firefox).

4. Unpack the contents of downloaded zip file. The contents can be used to load an unpacked extension.

**Important note**: GitHub stores artifacts for 90 days for pushes and pull requests.

## Build the extension from source code manually

Follow [these instructions][BuildInstructions] for details.

[Actions]: https://github.com/web-scrobbler/web-scrobbler/actions?query=workflow%3ABuild
[BuildInstructions]: https://github.com/web-scrobbler/web-scrobbler/wiki/Setup-development-environment
[BuildMasterOnly]: https://github.com/web-scrobbler/web-scrobbler/actions?query=workflow%3ABuild+branch%3Amaster