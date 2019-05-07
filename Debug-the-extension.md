## Introduction

In case something goes wrong and the extension is not working as you expect it to do, you will be asked for some logs. 

First, you should reproduce an issue you're experiencing. **It's important to reproduce the issue before copying logs.** After that follow the steps placed below to get debug logs.

**Note**: please do not paste logs in GitHub comment body directly; use pastebin service instead (e.g. [this one](https://pastebin.mozilla.org)). As an option, you can use `details` tag to make collapsible code block:
````html
<details>
  <summary>Debug log</summary><p>
  Here is the content of debug log:

  ```
  Paste debug log here.
  ```
</p></details>
````

### Example
<details>
  <summary>Debug log</summary><p>
  Here is the content of debug log:

```
chrome.storage.Core = {
  "appVersion": "2.16.3"
}
Bind Last.fm scrobbler
Unable to bind Libre.fm
Unable to bind ListenBrainz
```
</p></details>

## Logs of background scripts

### Chrome

1. Open the "Extensions" page (chrome://extensions/) in the browser and turn on the "Developer mode".
2. Look for "Web Scrobbler" and click on the "background page" link.

![Imgur](https://i.imgur.com/irRl5Ky.png)

3. Select the "Console" tab in the opened window. There are debug logs of the extension.

![Imgur](https://i.imgur.com/ZCMyzWg.png)

### Firefox

1. Click on the hamburger icon and select the "Add-ons" menu item.
2. Click on the cog icon and select the "Debug Add-ons" item.

![Imgur](https://i.imgur.com/hPZ0g0W.png)

3. Look for the "Web Scrobbler" entry, then click on "Debug" button.

![Imgur](https://i.imgur.com/JI34Vg2.png)

Within these logs, you can find a pattern. Every time you navigate to a supported page, responsible connector reports it is activated. The row will be similar to this:
```
Tab 1: Created controller for Google Play Music connector
```
From this row on, up to the next "Created controller for %1 connector" label everything is related to the mentioned page.

For example if you are experiencing problems with YouTube, look for a row where YouTube connector matches the url and copy that and ongoing rows to the place you are reporting the problem.

There can also be some red colored rows indicating serious errors. Usually they are just errors 400 (bad request), which means Last.fm did not validate the track title. Other red rows are most likely very important. Make sure you copy & post them too.

**The main idea is to reproduce an issue and collect debug logs using steps above. Please do not post logs until you reproduce an issue!**

## Logs of content scripts

Sometimes there's something wrong with the code that communicates with the web service directly. To understard the problem we also need logs of web page. You can collect them by using the following HOWTO:

1. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> when you're on the web page.
2. Select "Console" tab.

Copy all these logs and post them too.

## Reauthentication

If you can't reauthenticate via the button in the options page, please provide the options page logs:
1. Open the options page.
2. Expand "Accounts" section, sign out and sign in to your account(s).
3. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> combination.
4. Select "Console" tab and copy all logs.