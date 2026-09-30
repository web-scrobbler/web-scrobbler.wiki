
## Important notes

**Extensions installed as unsigned aren't updated automatically**. To update the extension you should download it and install as unsigned again.

Unsigned extensions are installed **as separate instances**. If you have Web Scrobbler installed from the App Store, you should disable it; otherwise you'll get double scrobbles.

## Download the extension

Follow [these instructions][get-build] to get extension builds.

## Install the extension

Here is a short guide how to install an unsigned extension on Safari.

1. Open Safari settings, hit "Advanced", and turn on "Show Develop menu in menu bar".<img alt="image" src="https://user-images.githubusercontent.com/69117606/234539219-00849ff4-fcca-435b-8531-5b8de5016e47.png">

2. Open the folder of the Safari extension in terminal, and run `chmod +x "Web Scrobbler.app/Contents/MacOS/Web Scrobbler"`. You may need to use sudo.

3. Navigate to **Developer** tab. Select <u>Allow unsigned extensions</u> in **Extensions** section and click **Add Temporary Extension** button at the bottom. <img width="836" height="594" alt="developer tab screenshot" src="https://github.com/user-attachments/assets/a04aff4d-750c-4094-a955-94d63a645d74" />

4. Navigate to the folder the extension is built in. There may be many builds for various browsers, but we are looking for the `safariraw` folder. Open that folder and click select. <img width="657" height="449" alt="Image" src="https://github.com/user-attachments/assets/50912ef4-a355-4e62-bde6-5a96750f94a9" />

5. After loading the temporary extension, navigate to the **Extensions** tab. The unsigned extension should be displayed now in the **Temporary** section <img width="836" height="594" alt="extension settings screenshot" src="https://github.com/user-attachments/assets/60b2a65d-3238-42ac-92ad-a4f1017994f9" />

You should now be able to enable the extension in the Safari extensions settings.

## Developing and Debugging

Once the extension is built and loaded the developer console can be opened by selecting **Web Extension Background Content** option in **Develop** menu in the menu bar. Selecting the profile under the Web Scrobbler extension will open the console.

<img width="319" height="220" alt="develop menu bar screenshot" src="https://github.com/user-attachments/assets/845bcc9d-d734-4594-9637-90900cb46ebf" />

Whenever changes have been made to the code, be sure to navigate to the **Extensions** tab in the **Safari settings** and click <u>Reload</u> for the Web Scrobbler temporary extension and reload the browser web page that is being used for testing.

[get-build]: https://github.com/web-scrobbler/web-scrobbler/wiki/How-to-get-builds