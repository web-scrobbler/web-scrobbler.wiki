The extension features two different 'connector' formats. These are the components that are constructed for a particular website to talk to the core, that analyses the webpage (for example a YouTube video) and extracts the relevant meta data. You don't need knowledge of how Chrome extensions work, but it could help if you want to dive deeper in to the core.

## V2
This is the recommended format which simplifies the whole process to as little as a couple of lines (see [`/connectors/v2/radionomy.js`][1]). However is extensible enough to allow for more advanced behavior.

The code is fairly self documented within the base controller which can be found at [`/core/content/connector.js`][2].

### Advanced tips
* Don't trim result in getter functions. It's done in the core.
* Don't use `|| null` check in getter functions. It's already done in the core.

```js
// Valid code
Connector.getArtist = function() {
    return $('.artist').attr('data');
};


// Invalid code
Connector.getArtist = function() {
    return $('.artist').attr('data') || null;
};
```

* Use 'getArtistTrack' function if artist and track info are placed into the single element.

```js
// Valid code
Connector.getArtistTrack = function() {
    return $('.artist-track').attr('data');
};


// Invalid code:
Connector.getArtist = function() {
    return $('.artist-track').attr('data').split('-')[0];
};
Connector.getTrack = function() {
    return $('.artist-track')..attr('data').split('-')[1];
};
```

### Examples of good connectors
* [`connectors/v2/daytrotter.js`][4] — an example of how to configure selectors for multiple players.
* [`connectors/v2/vk.js`][5] + [`connectors/v2/vk-dom-inject.js`][6] — use a custom script to get the song metadata, which could be useful in some cases.

## V1 (legacy)
We deprecated the v1 format but this information has been left in for completeness. The legacy communication between the core and connector is like this:

1. Connector analyzes the page that has loaded and extracts the song information (e.g. from title element, API,...).
2. Connector validates the song information via the core request `validate`
3. When the song starts playing, connector sends `nowPlaying` request with the song information to the core. If the validaton failed, don't send `artist` and `track` fields - leave them undefined. If the validation succeeded, you can fill them.
4. That's all :-) Everything else is done in the core.

To sum it up - connector only notifies about a song which has started playing. **And it has to notify even when the Artist-Track information is obviously wrong!** This enables the core to set up timer to scrobble and to give user possibility to fix the song information by themselves.

Also you must notify the core when the song stops playing unexpectedly - e.g. when the page (tab, window) is closed. This tells the core not to scrobble the song after the timer runs up. You can do this easily by adding a page `unload` handler.

### Footnote
If you don't understand firstly have a look at the existing V2 connectors ([`/connectors/v2/`][3]). Alternatively feel free to create a ticket and ask for help, or a PR with your current progress and there will be people willing to help you out!

[1]: https://github.com/david-sabata/web-scrobbler/blob/master/connectors/v2/radionomy.js
[2]: https://github.com/david-sabata/web-scrobbler/blob/master/core/content/connector.js
[3]: https://github.com/david-sabata/web-scrobbler/tree/master/connectors/v2
[4]: https://github.com/david-sabata/web-scrobbler/blob/master/connectors/v2/daytrotter.js
[5]: https://github.com/david-sabata/web-scrobbler/blob/master/connectors/v2/vk.js
[6]: https://github.com/david-sabata/web-scrobbler/blob/master/connectors/v2/vk-dom-inject.js
