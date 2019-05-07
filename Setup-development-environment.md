## Setup environment

Firstly, clone the project repository:
```
> git clone https://github.com/david-sabata/web-scrobbler.git
> cd web-scrobbler
```

Then, install dev dependencies. All dependencies can be installed by one command:
```
> npm install
```
Note that minimum required version of Node.js is v6.0.0.

We use Grunt to run tasks. You should install `grunt-cli` package as a global package to run Grunt tasks:
```
> npm install -g grunt-cli
```

## Compile and build the extension

Although the extension can be used as an unpacked one w/o any compilation process, it's recommended to compile it to apply browser-specific changes. You can compile the extension by a following way:
```
// grunt compile:browser
> grunt compile:firefox
> grunt compile:chrome
```

The compiled extension is located in `build` directory. You can install the extension from this directory using [this (Chrome)][1] or [this (Firefox)][2] guides.

Use `clean` command to remove compiled sources:
```
> grunt clean
```

## Test changes before push

Just run this command in the terminal:
```
> grunt
```

The Grunt is configured to check code using code linters; it also executes
core tests. Make sure this command exited w/o errors before pushing
the code. Otherwise, please fix all issues and run this command again (ESLint
is able to fix almost all issues, though).

If you write a connector, you can add a test for connector.
All tests are placed in `tests/connectors/` directory. You can run a single test
for connector by the following command:
```
> grunt test:connector
```
where `connector` is a filename of test file.
Make sure connector and test files have the same name.

[1]: https://github.com/david-sabata/web-scrobbler/wiki/Install-an-unpacked-extension
[2]: https://github.com/david-sabata/web-scrobbler/wiki/Install-a-temporary-add-on