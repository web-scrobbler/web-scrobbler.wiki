## Introduction

In case something goes wrong and the extension is not working as you expect it to do, you will be asked for some logs.

First, you should reproduce an issue you're experiencing. **It's important to reproduce the issue before copying logs.**

The basic actions to get proper logs:

1. If you have been asked to provide content script logs, click "Enable debug logging" as follows:
<img width="328" alt="Screenshot 2023-09-13 at 22 14 38" src="https://github.com/web-scrobbler/web-scrobbler/assets/69117606/ba261def-5e08-4099-8fc2-9a6dee5dcf20">

2. **Close the browser and launch it again.**
3. If you have been asked to provide background script/service worker logs, open the background script/service worker console as described for your browser below. (This script will be called background script or service worker depending on which browser you use. They are the same thing.)
4. Reproduce the issue.
5. Get debug logs and post them.

**Make sure not to open other (non-related to the issue) tabs to avoid adding unnecessary information in logs.**

If you have an issue related to UI (e.g. you can't sign in to a scrobbling service), check the [Logs of the options page](#logs-of-the-options-page) section.

Otherwise, please read the [Logs of content scripts](#logs-of-content-scripts) section.

In all cases please provide logs of the background script. Follow the [Logs of the background script](#logs-of-the-background-script) section for details.

## Providing debug logs

Please do not paste logs in a GitHub comment body directly; use a pastebin service instead (e.g. [this one][pastebin]). As an option, you can use `details` tag to make collapsible code block:

````html
<details>
  <summary>Debug log</summary>
  Here is the content of debug log: ``` Paste debug log here. ```
</details>
````

### Example of collapsible debug log

<details>
  <summary>Debug log</summary>
  Here is the content of debug log:

```
chrome.storage.Core = {
  "appVersion": "2.16.3"
}
Bind Last.fm scrobbler
Unable to bind Libre.fm
Unable to bind ListenBrainz
```
</details>

## Logs of the background script

### How to get logs on Chrome

1. Open the "Extensions" page (chrome://extensions/) in the browser and turn on the "Developer mode".
2. Look for "Web Scrobbler" and click on the "service worker" or "service worker (inactive)" link.

![image](https://github.com/web-scrobbler/web-scrobbler/assets/69117606/b81d6640-854d-48e3-9573-0dbeb428250d)

3. Select the "Console" tab in the opened window. There are debug logs of the extension.

![Imgur](https://i.imgur.com/ZCMyzWg.png)

### How to get logs on Firefox

1. Click on the hamburger icon and select the "Add-ons" menu item.
2. Click on the cog icon and select the "Debug Add-ons" item.

![Imgur](https://i.imgur.com/hPZ0g0W.png)

3. Look for the "Web Scrobbler" entry, then click on "Inspect" button.

![image](https://user-images.githubusercontent.com/713525/157977090-0284e72d-747e-4993-b1dd-350c53f25b3d.png)

### How to get logs on Safari

1. Enable Developer menu (See the first step of [Install as unsigned extension][unsigned-ext] if you don't already have it enabled).
2. Click Develop > Web Extension Background Pages > Web Scrobbler

<img width="653" alt="image" src="https://user-images.githubusercontent.com/69117606/234544222-4ddd3303-db60-41fe-99c9-906e7c75edcb.png">


## Logs of content scripts

Sometimes there's something wrong with the code that communicates with the web service directly. To understand the problem we also need logs of web page. You can collect them by using the following HOWTO:

1. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd> when you're on the web page. (<kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>I</kbd> on macOS.)
2. Select "Console" tab.

Copy all these logs and post them too.

## Logs of the options page

If you can't authenticate via the "Sign in" link in the options page, or have issues with the extension options, please provide the options page logs:

1. Open the options page.
2. Expand "Accounts" section, sign out and sign in to your account(s).
3. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> combination. (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> on macOS.)
4. Select "Console" tab and copy all logs.

[pastebin]: https://pastebin.com/
[unsigned-ext]: https://github.com/web-scrobbler/web-scrobbler/wiki/Install-as-unsigned-extension
