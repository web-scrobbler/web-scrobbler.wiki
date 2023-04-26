## Important notes

**Extensions installed as unsigned aren't updated automatically**. To update the extension you should download it and install as unsigned again.

Unsigned extensions are installed **as separate instances**. If you have Web Scrobbler installed from the App Store, you should disable it; otherwise you'll get double scrobbles.

## Download the extension

Follow [these instructions][get-builds] to get extension builds.

## Install the extension

Here is a short guide how to install an unsigned extension on Safari.

1. Open Safari settings, hit "Advanced", and turn on "Show Develop menu in menu bar".

<img width="723" alt="image" src="https://user-images.githubusercontent.com/69117606/234539219-00849ff4-fcca-435b-8531-5b8de5016e47.png">

2. Open the folder of the Safari extension in terminal, and run `chmod +x "Web Scrobbler.app/Contents/MacOS/Web Scrobbler"`. You may need to use sudo.

3. Secondary click/right click the Web Scrobbler application, and hit open. It will give you a warning that you can ignore, and then launch the application. You cannot double click to open, as the warning given by MacOS will not be ignoreable.

4. You should now be able to enable the extension in the Safari extensions settings.