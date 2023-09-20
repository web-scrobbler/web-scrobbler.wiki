As of version 3.2.0, Web Scrobbler offers a webhook connection.
If a user adds a URL as a webhook, a request will be sent out on various events occurring within the extension.

The requests look like this:
```ts
{
  "eventName": string,
  "data": {
    "song": Song,
    "isLoved"?: boolean // only sent for "loved" event.
  }
}
```

The song object mostly reflects the BaseSong type in the extension code, except it does not have the methods.
<details>
<summary>Here is an example of a song object</summary>

```JSON
{
  "parsed": {
    "track": "Stand By Me",
    "artist": "ヤユヨ",
    "albumArtist": null,
    "album": null,
    "duration": 283,
    "uniqueID": "1pYg6pWwELg",
    "currentTime": 2,
    "isPlaying": true,
    "trackArt": null,
    "isPodcast": false,
    "originUrl": "https://youtu.be/1pYg6pWwELg",
    "isScrobblingAllowed": true
  },
  "processed": {
    "track": "Stand By Me",
    "artist": "ヤユヨ",
    "albumArtist": null,
    "duration": 283
  },
  "noRegex": {
    "track": "Stand By Me",
    "artist": "ヤユヨ",
    "albumArtist": null,
    "duration": null
  },
  "flags": {
    "isScrobbled": false,
    "isCorrectedByUser": false,
    "isRegexEditedByUser": {
      "track": false,
      "artist": false,
      "album": false,
      "albumArtist": false
    },
    "isAlbumFetched": true,
    "isValid": true,
    "isMarkedAsPlaying": true,
    "isSkipped": false,
    "isReplaying": false
  },
  "metadata": {
    "userloved": true,
    "startTimestamp": 1695212956,
    "label": "YouTube",
    "trackArtUrl": "https://coverartarchive.org/release/da3ec572-fb09-4424-8c9c-858dfde2c3d3/front-500",
    "artistUrl": "https://www.last.fm/music/%E3%83%A4%E3%83%A6%E3%83%A8",
    "trackUrl": "https://www.last.fm/music/%E3%83%A4%E3%83%A6%E3%83%A8/_/Stand+By+Me",
    "userPlayCount": 56
  },
  "connectorLabel": "YouTube",
  "controllerTabId": 1603388632
}
```

</details>

The types of `eventName` and when they are invoked are as follows:

- `"nowplaying"`: invoked when the extension tries to send a now playing request to scrobblers.
- `"scrobble"`: invoked when the extension tries to send a request to scrobble to scrobblers.
- `"loved"`: invoked when the extension tries to send a request to toggle the love status to scrobblers.
- `"paused"`: invoked when the `isPlaying` state is changed to `false`.
- `"resumedplaying"`: invoked when the `isPlaying` state is changed to `true`.