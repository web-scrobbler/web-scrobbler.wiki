## Setup environment

Firstly, clone the project repository:

```bash
git clone https://github.com/web-scrobbler/web-scrobbler.git
cd web-scrobbler
```

Then, install dependencies; they can be installed in a following way:

```bash
npm install
```

If you are running a non-x64 system, you might get a node-gyp error while running npm install due to node-canvas not having a prebuilt binary and requiring some external dependencies. See the [compiling section in the node-canvas readme](https://github.com/Automattic/node-canvas/blob/master/Readme.md) for detailed instructions on installing dependencies according to your OS. Try rerunning npm install after installing dependencies.

The minimal Node.js version is specified in the `.nvmrc` file. We recommend using [mise][4] which will make it easier for you to manage multiple node versions and switching versions between projects.

Make sure to enable this configuration flag:

```bash
mise settings add idiomatic_version_file_enable_tools node
```

[Further reading][5].

## Build and pack the extension

Although the extension can be used as an unpacked one w/o any compilation process, it's recommended to build it to apply browser-specific changes. You can build the extension by a following way:

```bash
npm run build firefox
# or
npm run build chrome
# or (requires xcodebuild)
npm run build safari
```

The built extension is located in `build/{browser}` directory. You can install the extension from this directory using [this (Chrome)][1], [this (Firefox)][2], or [this (Safari)][3] guide.

If you want to pack the extension in a zipball, you can use these commands:

```bash
npm run dist firefox
# or
npm run dist chrome
```

The target file is located in the root directory of the project.

## Test changes before push

Automatically fix any formatting issues:

```bash
npm run prettierfix
```

And then run these commands:

```bash
# Linter checks
npm run lint

# Tests
npm run test

# Typescript issues
npm run checkts
```

Make sure these commands exit without errors before pushing the code. Otherwise, please fix all issues and run this command again.

**Note** ESLint is able to fix almost all issues related to JavaScript code.

**Note:** The `lint` command may change the source code so make sure to stage any fixed changes.

[1]: https://github.com/david-sabata/web-scrobbler/wiki/Install-an-unpacked-extension
[2]: https://github.com/david-sabata/web-scrobbler/wiki/Install-a-temporary-add-on
[3]: https://github.com/web-scrobbler/web-scrobbler/wiki/Install-as-unsigned-extension
[4]: https://mise.jdx.dev
[5]: https://mise.jdx.dev/lang/node.html
