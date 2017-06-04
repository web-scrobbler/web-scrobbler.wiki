In case something goes wrong and the extension is not working as you expect it to do, you will be asked for some logs. Here are steps to get them.

**Note**: please do not paste logs in GitHub comment body directly; use pastebin service instead (e.g. [this one](https://pastebin.mozilla.org)).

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

Within these logs, you can find a pattern. Every time you navigate to a supported page, responsible connector reports it is activated. The row will be similar to this: `connector YouTube matched for http://www.youtube.com/watch?v=3VvZskrI9S0`.
From this row on, up to the next "connector matched..." everything is related to the mentioned page.

For example if you are experiencing problems with YouTube, look for a row where YouTube connector matches the url and copy that and ongoing rows to the place you are reporting the problem.

There can also be some red colored rows indicating serious errors. Usually they are just errors 400 (bad request), which means Last.fm did not validate the track title. Other red rows are most likely very important. Make sure you copy & post them too.

Sometimes there's something wrong with the code that communicates with the web service directly. To understard the problem we also need logs of web page. You can collect them by using the following HOWTO:

1. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd> when you're on the web page.
2. Select "Console" tab.

Copy all these logs and post them too.