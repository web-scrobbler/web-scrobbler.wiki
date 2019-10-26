## Setup environment

Firstly, clone the project repository:
```
> git clone https://github.com/david-sabata/web-scrobbler.git
> cd web-scrobbler
```

Then, install dev dependencies. We use Yarn to maintain dependencies, so they can be installed in a following way:
```
> yarn install
```
The minimal Node.js version is specified in the `package.json` file.

## Compile and build the extension

Although the extension can be used as an unpacked one w/o any compilation process, it's recommended to compile it to apply browser-specific changes. You can compile the extension by a following way:
```
> yarn run grunt compile:firefox
or
> yarn run grunt compile:chrome
```

The compiled extension is located in `build` directory. You can install the extension from this directory using [this (Chrome)][1] or [this (Firefox)][2] guides.

Building is just packing compiled sources in a zipball:
```
> yarn run grunt build:firefox
or
> yarn run grunt build:chrome
```

Use `clean` command to remove compiled sources:
```
> yarn run grunt clean
```

## Test changes before push

Just run these commands in the terminal:
```
> yarn run grunt lint
> yarn run grunt test
```

Make sure these commands exit w/o errors before pushing the code. Otherwise, please fix all issues and run this command again (ESLint is able to fix almost all issues, though).

[1]: https://github.com/david-sabata/web-scrobbler/wiki/Install-an-unpacked-extension
[2]: https://github.com/david-sabata/web-scrobbler/wiki/Install-a-temporary-add-on