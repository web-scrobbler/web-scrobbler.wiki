## Setup environment

Firstly, clone the project repository:

```sh
> git clone https://github.com/web-scrobbler/web-scrobbler.git
> cd web-scrobbler
```

Then, install dependencies; they can be installed in a following way:

```sh
> npm install
```

The minimal Node.js version is specified in the `.nvmrc` file. We recommend using either [nvm][3] or [fnm][4] which will make it easier for you to manage multiple node versions and switching versions between projects.

## Build and pack the extension

Although the extension can be used as an unpacked one w/o any compilation process, it's recommended to build it to apply browser-specific changes. You can build the extension by a following way:

```sh
> npx grunt build:firefox
# or
> npx grunt build:chrome
```

The built extension is located in `build` directory. You can install the extension from this directory using [this (Chrome)][1] or [this (Firefox)][2] guides.

If you want to pack the extension in a zipball, you can use these commands:

```sh
> npx grunt dist:firefox
or
> npx grunt dist:chrome
```

The target file is located in the root directory of the project.

Use `clean` command to remove `build` directory:

```sh
> npx grunt clean:build
```

or to remove the packed extension:

```sh
> npx grunt clean:dist
```

## Test changes before push

Just run these commands in the terminal:

```sh
> npx grunt lint
> npx grunt test
```

Make sure these commands exit w/o errors before pushing the code. Otherwise, please fix all issues and run this command again. Note that ESLint is able to fix almost all issues related to JavaScript code.

**Note:** The `lint` command may change the source code so make sure to stage any fixed changes.

[1]: https://github.com/david-sabata/web-scrobbler/wiki/Install-an-unpacked-extension
[2]: https://github.com/david-sabata/web-scrobbler/wiki/Install-a-temporary-add-on
[3]: https://github.com/nvm-sh/nvm
[4]: https://github.com/Schniz/fnm
