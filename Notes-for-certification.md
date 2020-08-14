## Credentials

Demo credentials for Last.fm are available upon request. Alternatively, you can [sign up][lastfm-sign-up] to Last.fm manually.

## Features test

1. Install the extension

    1. Install the extension from the Microsoft Store.
    2. When prompted, opt-in or opt-out of our privacy policy.

2. Login to Last.fm

    1. Go to the extension's option page to login. _Users know they have to login before any scrobbler can work._
    2. Click on the "Accounts" collapsed card to expand it.
    3. Sign-in to the Last.fm scrobbling services.
        - In this demo, we'll use "Last.fm" with the provided credentials. The extension works in the same way with other scrobbling providers.
    4. When redirected to the Last.Fm Login page, enter the following test credentials and click "Let me in"
        - Account: WebScrobblerDmo
        - Password: ******************
    5. If redirect to a "Connect Application" page on Last.fm, allow the extension to work by clicking "Yes, allow access".
    6. Once you see "Application Authenticated" on Last.fm, you can close the Last.fm tab.
    - _In the option's extension page, you should now see "You are signed in as WebScrobblerDmo." under Accounts > Last.fm_

3. Test scrobbling from the extension

    1. Go to [any song on YouTube](https://www.youtube.com/watch?v=dQw4w9WgXcQ).
    2. See that the state of the extension's icon has changed to a green checkmark.
        - It means that the scrobbling has been saved to your Last.fm account.

4. _(Optional)_ See scrobbled tracks on Last.fm

    1. Go on the [demo account Last.fm page][last-fm-demo-profile].
    2. While the song is playing, it should appear as "Scrobbling now".
    3. After the song has played, it should appear in the track history, with a time.

[last-fm-sign-up]: https://www.last.fm/join
[last-fm-demo-profile]: https://www.last.fm/user/WebScrobblerDmo