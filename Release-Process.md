This document describes the process in how the extension is published.

We use `grunt-bump`

Publishing should be done automatically via Travis, however there is still a way to do this process manually.

## Travis CI 

```
./node_modules/.bin/grunt release:<type>
```

Where `<type>` is any input valid for [grunt-bump][0] normally `major`, `minor`, or `patch`


[0]: https://github.com/vojtajina/grunt-bump