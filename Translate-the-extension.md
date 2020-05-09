## Introduction

We use [Transifex][transifex] to maintain translations of this project. If you are not familiar with this service, you can read [Transifex Documentation][transifex-docs] to get started.

## Add new translation

Here are steps to translate the extension to a specific language.

1. Join [our team][transifex-team] on Transifex.
2. Translate resources using Transifex web interface.

Other actions, e.g. submitting a new PR with changes, are not required.

The project is configured to sync reviewed translations automatically. So, although you can copy source translation and translate this copy to another language using a text editor on your PC, Transifex is **required** to make and update translations.

## Update source translation

Transifex does not allow to edit source translation, so it should be edited manually using any text editor.

Transifex is set up to update source translations automatically from the project repository; you should update source translation by pushing changes to the master branch only.

## Translation status

![Translations of messages.json file][chart-messages] ![Translations of messages.json file][chart-privacy]

[chart-messages]: https://www.transifex.com/projects/p/web-scrobbler/resource/messages-json--master/chart/image_png
[chart-privacy]: https://www.transifex.com/projects/p/web-scrobbler/resource/privacy-md--master/chart/image_png
[transifex-docs]: https://docs.transifex.com/getting-started-1/translators
[transifex-team]: https://www.transifex.com/web-scrobbler/web-scrobbler/
[transifex]: https://www.transifex.com/
