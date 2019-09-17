## Introduction

We use [Transifex][3] to maintain translations of this project. If you are not familiar with this service, you can read [Transifex Documentation][2] to get started.

## Add new translation

Here are steps to translate the extension to a specific language.

### Translate on Transifex

1. Join [our team][1] on Transifex.
2. Translate the `messages.json` file using Transifex web interface.

**TODO**: Change this because of Transifex integration (we need to test how it works before change this document).

### Make a pull request with translated file

1. Download the translated `message.json` file and add it to repository.  
You can download the file using Transifex web interface, or [`tx`][4] tool by running `tx pull -l LANG` in the project working directory.  
Note that `tx pull` won't pull the translation if the local file is newer that the one on the Transifex server. To force pull you can use `-f` flag: `tx pull -l LANG -f`.
2. Commit and push changes, then open a new pull request with proposed changes.

If you're not familiar with Git/GitHub and don't know how to submit pull requests, feel free to create new issue and ask developers to update translated files from Transifex.

Althought you can copy source translation and translate this copy to another language using a text editor on your PC, Transifex is required to make and update translations.

## Update source translation

Transifex does not allow to edit source translation, so it should be edited manually using any text editor.

Transifex is set up to update source translations automatically from the project repository; you should update source translation by pushing changes to the master branch only.

[1]: https://www.transifex.com/web-scrobbler/web-scrobbler/
[2]: https://docs.transifex.com/getting-started/translators/
[3]: https://www.transifex.com/
[4]: https://docs.transifex.com/client/introduction