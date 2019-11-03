## Setup environment

Firstly, clone the project repository:
```sh
> git clone https://github.com/web-scrobbler/web-scrobbler.git
> cd web-scrobbler
```

Then, install dev dependencies. We use Yarn to maintain dependencies, so they can be installed in a following way:
```sh
> yarn install
```
The minimal Node.js version is specified in the `package.json` file.

## Build and packing the extension

Although the extension can be used as an unpacked one w/o any compilation process, it's recommended to build it to apply browser-specific changes. You can build the extension by a following way:
```sh
> yarn run grunt build:firefox
# or
> yarn run grunt build:chrome
```

The built extension is located in `build` directory. You can install the extension from this directory using [this (Chrome)][1] or [this (Firefox)][2] guides.

If you want to pack the extension in a zipball, you can use these commands:
```sh
> yarn run grunt dist:firefox
or
> yarn run grunt dist:chrome
```
The target file is located in the root directory of the project.

Use `clean` command to remove `build` directory:
```sh
> yarn run grunt clean:build
```
or to remove the packed extension:
```sh
> yarn run grunt clean:dist
```

## Test changes before push

Just run these commands in the terminal:
```sh
> yarn run grunt lint
> yarn run grunt test
```

Make sure these commands exit w/o errors before pushing the code. Otherwise, please fix all issues and run this command again. Note that ESLint is able to fix almost all issues related to JavaScript code.

[1]: https://github.com/david-sabata/web-scrobbler/wiki/Install-an-unpacked-extension
[2]: https://github.com/david-sabata/web-scrobbler/wiki/Install-a-temporary-add-on