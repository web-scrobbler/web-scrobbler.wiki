## v2.32.0

Added a new util function `Util.isElementVisible` which checks if an element matching a given selector is visible.

Added a `Util.splitArtistAlbum` function which splits an "Artist - Album" string to an object containing artist and album names.

## v2.31.0

jQuery usage is deprecated. The jQuery dependency will be removed in a next major version.

Added support for MediaSession API. This support can be enabled by calling `Connector.useMediaSessionApi` function.

Added new util functions:

- `Util.getAttrFromSelectors` which returns an attribute value of an element matching a given selector.
- `Util.hasElementClass` which checks if an element matching a given selector has a given class.

These functions are supposed to be used in new connectors. New connectors should also use DOM API instead of jQuery.

## v2.27.0

Added a new `Util.getSecondsFromSelectors` function to extract seconds from an element matching a given selector.

## v2.26.0

Added a new function to check if a current track is a podcast:

```js
Connector.isPodcast = () => {
  // ...
};
```

The core has a new (optional) feature to skip podcasts, and it's uses the value returned by this function to detect if a track is podcast actually.

Default implementation of the function returns `false`; override this function for more complex behavior only.

If you implement a connector for a website contains podcasts only, make sure to return `true` always:

```js
Connector.isPodcast = () => true;
```

## v2.25.0

Added the `Connector.getTrackInfo` function. This function is useful in cases when a track info is placed in a single source; so you can return the track info by accessing this source once:

```js
// Called first
Connector.getTrack = () => {
    return ...;
};

// Called after the `Connector.getTrack` function.
Connector.getTrackInfo = () => {
    const [artist, album] = getArtistAlbum();
    return { artist, album };
};

// All three properties will be applied.
```

Removed `Util.makeEmptyArtistTrack` function. The result of this function was used as a fallback value in the overriden `Connector.getArtistTrack` functions. Now you can freely return `null` in the `Connector.getArtistTrack` function and similar ones.

## v2.24.0

Added the `id` property for supported websites. Read below how to assign IDs for new connectors.

Added the `Util.extractImageUrlFromSelectors` function to get image URL from elements.

Added the `Util.processSoundCloudTrack` function to process track names for SoundCloud-based websites.

## v2.23.0

Remaining time is now used to calculate song duration if it's missing.

## v2.21.0

Improved Connector API to allow developers to write new connectors much easier:

- Added support for arrays of selectors. Now you can define multiple selectors:

```js
// The text of first non-empty element will be used.
Connector.artistSelector = [".artist", '[data="artist"]'];
```

- Added support for pause button selector:

```js
// If the element matches `.pause-icon` selector is visible,
// the connnector sets playing state to paused.
Connector.pauseButtonSelector = ".pause-icon";
```

- Added support for albumArtist property:

```js
Connector.albumArtistSelector = '.albumArtist';
// or
Connector.getAlbumArtist = () => {
    return $('[data="albumArtist"]).attr('content');
};
```

- Updated behaviour of default getters.
  Previously, if some selector is defined, and the respective getter wasn't overriden, the getter returned the text of all elements matched the selector. Now the getter returns the text of first non-empty element matched by the selector:

```html
<!-- Website code -->
<div class="player">
  <span class="artist">Artist name</span>
</div>
<div class="miniplayer">
  <span class="artist">Artist name</span>
</div>
```

```js
// Connector code
Connector.artistSelector = ".artist";

// Previous behaviour: artist is "ArtistArtist"
// Current behaviour: artist is "Artist"
```

All getters use `Util.getTextFromSelectors` function by default. Feel free to use this function in your connectors.

## v2.17.0

Reorganized usage of metadata filters:

- The `Connector.filter` property is now for internal use;
- The `Connector.applyFilter` function should be called to apply your own filters.

## v2.4.0

Changed configuring of custom metadata filters:

- Use the `Connector.applyFilter` function to apply your own metadata filter;
- Use the `Connector.filter` property to apply YouTube or Remastered filter;
- Use the `MetadataFilter.extend` function to merge two metadata filters.

## v2.3.0

Extended Connector API. Added two new functions:

- `Connector.injectScript`, which allows to inject a custom script into a page and setup event listener.
- `Connector.onScriptEvent`, which is called when the custom script sends an event. This function is supposed to be overriden.

## v1.66.0

Added a `Connector.onReady` function. This function is called when a conector is injected and is ready to listen website changes.

Added a `Connector.isTrackArtDefault` function.

Renamed the `Connector.trackArtImageSelector` property to `Connector.trackArtSelector`.

## v1.64.0

Added a `Connector.isScrobblingAllowed` function. This function is similar to the `Connector.isStateChangeAllowed` one,
but it also resets the connector state to prevent scrobbling a now playng song.

Removed `underscore` dependency.

## v1.63.0

Added an ability to define time info. This could be useful for websites which provide time info in a single element.
This is possible by using a `Connector.getTimeInfo` function and a `Connector.timeInfoSelector` property.

Allowed connectors to reset the connector state via a `Connector.resetState` function.

Moved all helper functions to a new `Util` module.

## v1.60

Added initial support for custom metadata filters. You can create a new filter using `MetadataFilter` constructor.

Added a `Connector.filter` property to apply custom filters.

Added a `Connector.splitArtistTrack` function to split a given string to an ArtistTrack object.

## v1.49

Added a `Connector.isStateChangeAllowed` function to ignore certain connector states.

## v1.48

Added support for track arts via a `Connector.trackArtImageSelector` property or a `Connector.getTrackArt` function.

## v1.44

Added initial support for v2 connectors via a `Connector` object.
