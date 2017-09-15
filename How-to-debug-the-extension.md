In case something goes wrong and the extension is not working as you expect it to do, you will be asked for some logs. 

First, you should reproduce an issue you're experiencing. After that follow the steps placed below to get debug logs.

**Note**: please do not paste logs in GitHub comment body directly; use pastebin service instead (e.g. [this one](https://pastebin.mozilla.org)). As an option, you can use `details` tag to make collapsible code block:
```html
<details>
  <summary>Debug log</summary>
  Here is content of debug log
</details>
```

## Logs of background scripts

### Chrome

1. Open [chrome://extensions/](chrome://extensions/) and check the "Developer mode" checkbox on the top right corner.
![Imgur](http://i.imgur.com/csfRPRf.png)

2. Look for "Last.fm Scrobbler". There will be a "background page" link, which you need to click.
![Imgur](http://i.imgur.com/r1ZMfMM.png)

3. A popup pops up, in which you need to switch to the "Console" tab. There are logs from the extension.
![Imgur](http://i.imgur.com/iokzu34.png)

### Firefox

1. Open [about:addons](about:addons) and select "Debug addons".
![Imgur](http://i.imgur.com/9iRArpK.png)
2. Look for "Last.fm Scrobbler" entry, then select "Debug" button.
![Imgur](http://i.imgur.com/lOhiTNf.png)

Within these logs, you can find a pattern. Every time you navigate to a supported page, responsible connector reports it is activated. The row will be similar to this:
```
Tab 1: created controller for connector: {"label":"Google Play Music","matches":["*://play.google.com/music/*"],"js":["connectors/googlemusic.js"]}
```
From this row on, up to the next "created controller for connector..." label everything is related to the mentioned page.

For example if you are experiencing problems with YouTube, look for a row where YouTube connector matches the url and copy that and ongoing rows to the place you are reporting the problem.

There can also be some red colored rows indicating serious errors. Usually they are just errors 400 (bad request), which means Last.fm did not validate the track title. Other red rows are most likely very important. Make sure you copy & post them too.

## Logs of content scripts

Sometimes there's something wrong with the code that communicates with the web service directly. To understard the problem we also need logs of web page. You can collect them by using the following HOWTO:

1. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> when you're on the web page.
2. Select "Console" tab.

Copy all these logs and post them too.

## Reauthentication

If you can't reauthenticate via the button in the options page, please provide the options page logs:
1. Open the options page.
2. Click on the reauth button.
3. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> combination.
4. Select "Console" tab and copy all logs.