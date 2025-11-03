## 🌎 Introduction

The connector supports multiple languages with the locales residing in `./src/_locales/`.

The default locale is `en` (en-US) and **must** contain translations for all new features. These changes are automatically synced on merge to our [Crowdin project][crowdin] for translation.

## ⬆️ Add or Update Translations

Translations for the project are managed externally using on [our project on Crowdin][crowdin]

You should not manually edit the non-default locale files in `./src/_locales/`. Instead, you can contribute or update translations directly on the platform.

Once translations are approved and merged on Crowdin, they will be periodically pulled into the repository.

[crowdin]: https://crowdin.com/project/web-scrobbler-extension