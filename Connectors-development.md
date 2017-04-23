The extension features two different 'connector' formats. These are the components that are constructed for a particular website to talk to the core, that analyses the webpage (for example a YouTube video) and extracts the relevant meta data. You don't need knowledge of how Chrome extensions work, but it could help if you want to dive deeper in to the core.

## V2
This is the recommended format which simplifies the whole process to as little as a couple of lines (see [`/connectors/radionomy.js`][1]). However is extensible enough to allow for more advanced behavior.

The code is fairly self documented within the base connector which can be found at [`/core/content/connector.js`][2].

### Tips
* Don't trim result in getter functions. It's done in the core.
* Don't use `|| null` check in getter functions. It's already done in the core.

```js
// Good
Connector.getArtist = function() {
    return $('.artist').attr('data');
};


// Bad
Connector.getArtist = function() {
    return $('.artist').attr('data') || null;
};
```

* Use '`getArtistTrack`' function if artist and track info are placed into the single element.

```js
// Good
Connector.getArtistTrack = function() {
    return $('.artist-track').attr('data');
};


// Bad
Connector.getArtist = function() {
    return $('.artist-track').attr('data').split('-')[0];
};
Connector.getTrack = function() {
    return $('.artist-track').attr('data').split('-')[1];
};
```

### Metadata filters

The metadata filter is an object that changes song metadata using filter function. Some filter functions are already in `filter` module; you can create your own filter functions, though. Also, there are several filter objects available out-of-the-box, e.g. the one which removes unnecessary garbage from Youtube video titles. You can use these objects, as well as filter functions, in your own connectors.

You can use custom filter by defining `Connector.filter` property:
```js
/* global Connector, MetadataFilter */

// A filter that converts song info to upper case
Connector.filter = new MetadataFilter({all: (text) => {
    return text.toUpperCase();
}});
```

You can find documentation of this module in the `filter.js` file.

### Utility functions

The `util` module contains some useful functions which make the connectors development easier. Check the `util.js` file for documentation.

### Examples of good connectors
* [`connectors/daytrotter.js`][4] — an example of how to configure selectors for multiple players.
* [`connectors/vk.js`][5] + [`connectors/vk-dom-inject.js`][6] — use a custom script to get the song metadata, which could be useful in some cases.

## V1 (legacy)
We deprecated the v1 format but this information has been left in for completeness. The legacy communication between the core and connector is like this:

1. Connector analyzes the page that has loaded and extracts the song information (e.g. from title element, API,...).
2. Connector validates the song information via the core request `validate`
3. When the song starts playing, connector sends `nowPlaying` request with the song information to the core. If the validaton failed, don't send `artist` and `track` fields - leave them undefined. If the validation succeeded, you can fill them.
4. That's all :-) Everything else is done in the core.

To sum it up - connector only notifies about a song which has started playing. **And it has to notify even when the Artist-Track information is obviously wrong!** This enables the core to set up timer to scrobble and to give user possibility to fix the song information by themselves.

Also you must notify the core when the song stops playing unexpectedly - e.g. when the page (tab, window) is closed. This tells the core not to scrobble the song after the timer runs up. You can do this easily by adding a page `unload` handler.

## How to name connector file

1. The connector filename should match the second-level (or lower-level) domain of the service, e.g. for `youtube.com` correct name is `youtube.js`. Don't include top-level domain (TLD) in the filename except in the case specified below.
2. If two different connectors covers different services with the same domains, but different TLDs, the connector filename should contain both domain and TLD joined by dot symbol, e.g. `example.com.js` and `example.org.js`.
3. If the service uses hostname which contains lower-level domains, they should be joined by hyphen symbol in reversed order, e.g. `yandex-radio.js` for `radio.yandex.ru`, `spotify-open.js` for `open.spotify.com`.
4. If the TDL is a part of the service name (e.g. Listen.moe), include it in the connector filename (`listen.moe.js`).
5. If the company uses the same players (player libraries/engines) for different services (e.g. Wonder, Radiotunes), use the domain of primary service (company name, player library/engine name) for the connector name.

Feel free to name the connector in another way, if current rules dont't fit or reduce readability.

## Footnote
If you don't understand firstly have a look at the existing V2 connectors ([`/connectors/`][3]). Alternatively feel free to create a ticket and ask for help, or a PR with your current progress and there will be people willing to help you out!

[1]: https://github.com/david-sabata/web-scrobbler/blob/master/connectors/radionomy.js
[2]: https://github.com/david-sabata/web-scrobbler/blob/master/core/content/connector.js
[3]: https://github.com/david-sabata/web-scrobbler/tree/master/connectors/
[4]: https://github.com/david-sabata/web-scrobbler/blob/master/connectors/daytrotter.js
[5]: https://github.com/david-sabata/web-scrobbler/blob/master/connectors/vk.js
[6]: https://github.com/david-sabata/web-scrobbler/blob/master/connectors/vk-dom-inject.js
