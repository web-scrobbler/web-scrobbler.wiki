This document describes the process in how the extension is published.

Publishing should be done automatically via Travis, however there is still a way to do this process manually.

## Travis CI 

This is the default way deploys should be carried out.

### Prerequisites

Create a new file `.publish/github.json` with the following structure.

```json
{
  "token": "<token>"
}
``` 

Where `<token>` is the value of a personal token generated with [full repo access][1].

### Release

Ensure that you are on master and have the latest master branch checked out.

Then run: 

```
./node_modules/.bin/grunt release:<type>
```

Where `<type>` is any input valid for [grunt-bump][0] normally `major`, `minor`, or `patch`

Once complete, go to Github and publish the drafted release and provide the tag name that you expect.

[0]: https://github.com/vojtajina/grunt-bump
[1]: https://github.com/settings/tokens/new
