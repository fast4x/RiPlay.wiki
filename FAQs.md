

# RiPlay FAQ

Information about how to use a feature can be found at [How to use the app](https://github.com/fast4x/RiPlay/wiki/How-to-use-the-app).

## Is RiPlay processing personal data?

NO, RiPlay does not process or save personal data of any kind.

## How often is a new version released?

There is a weekly release every Friday 15:00~23:00 (UTC+0).

## Why does it no longer show album art on the lockscreen since Android 11?

This feature are unavailable since Android 11 above. Though present from Android 5 through 10, they decided to remove it without explanation from Android 11 and future version despite the protests.

See:
- [article in 9to5Google](https://9to5google.com/2020/08/02/android-11-lockscreen-art/)
- [comment at r/androidapps](https://www.reddit.com/r/androidapps/comments/i1ej83/google_we_no_longer_show_album_art_on_the_lock/)
- [comment at r/AndroidQuestions](https://www.reddit.com/r/AndroidQuestions/comments/xyqo0j/lockscreen_cover_art_for_android_12/)

## This is the format for the Enternal Playlists csv.

Track Name;Artist Name(s);Album Name;Track Duration (ms);Explicit

## How to Import Playlists from Spotify

1. open https://exportify.app/ and select 'English' Language (THIS IS IMPORTANT).
2. Export the spotify playlist you want and Download the .csv file.
3. Import the .csv in RiPlay
4. Open the Imported Playlist and Let it Finish Matching the Songs

## How to play video?

RiPlay currently does not support video playback, however RiPlay does support audio playback.

## Why does the app close automatically after I pause it for a while?

This usually happens because Android automatically closes the app after a certain period of inactivity. To prevent this behaviour, we recommend enabling the Invincible Service and Disable battery optimizations for RiPlay. This will allow the app to stay in memory even if it's not actively used for a long time.

## What permissions are used?

| Permission | Why |
|------------|-----|
| android.permission.INTERNET | Needed to connect to the Internet |
| android.permission.ACCESS_NETWORK_STATE | Needed to check state of internet connection |
| android.permission.POST_NOTIFICATIONS | Needed to run as a service |
| android.permission.RECEIVE_BOOT_COMPLETED | Needed to start as a service after device reboot |
| android.permission.WAKE_LOCK | Needed to prevent device from going into suspension when playing a song (if enabled Keep Screen On in settings) |
| android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS | Needed to prevent the device from restricting battery use |
| android.permission.FOREGROUND_SERVICE | Needed to play music even when the screen goes off or the app is closed |
| android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK | (ADDED SINCE 0.6.20) Similar to android.permission.FOREGROUND_SERVICE |
| android.permission.FOREGROUND_SERVICE_DATA_SYNC | (ADDED SINCE 0.6.20) Needed to download songs |
| android.permission.READ_MEDIA_AUDIO | Needed to read local songs |
| android.permission.RECORD_AUDIO | Needed ONLY if you want to use visualizer effect (disabled by default). Permission required ONLY when you enable the Visualizer option from the settings. (More information in Visualizer \| Android Developers) |
| android.permission.MODIFY_AUDIO_SETTINGS | Needed to only show the microphone settings page. Depends on android.permission.RECORD_AUDIO |
| android.permission.READ_EXTERNAL_STORAGE | Needed to read local music up to Android 12 |
| android.permission.WRITE_EXTERNAL_STORAGE | Needed to download song up to Android 11 |
| android.permission.READ_MEDIA_VISUAL_USER_SELECTED | Needed for selecting playlist file to import in Library up to Android 13 |

## Why does Android Auto not see RiPlay?

Follow this steps:
- Check that RiPlay has Android Auto support enabled. Go to the Hamburger menu (top right corner in the main page) -> Settings -> Miscellaneous tab -> Android Auto section.
- Check that Android Auto has developer options enabled. Go to the "Settings" app on your phone, search for "Android Auto", open the first search result, click 10 times in a row on the version number at the bottom of the page.
- Then click the three-dot menu in the top right corner -> Developer Settings -> check "Unknown sources"
- Go back to the main page of Android Auto settings, click on "Customize launcher", check RiPlay. If RiPlay doesn't appear, disconnect the phone from your car, close everything, and open the Android Auto settings again.

## What is the csv file structure for importing a playlist in Library?

First line contain titles fields **PlaylistBrowseId;PlaylistName;MediaId;Title;Artists;Duration;ThumbnailUrl** Other lines contains data fields to import, **all fields are separated by ;** CSV files is a text file and can create/edit with text editor or any spreadsheet editor.

## How do I get log files in case of a crash?

RiPlay has an internal logging mechanism which records (once enabled) crashes. To get the crash log do the following steps:

1. Go to `Settings > Miscellaneous > Debug`.
2. Enable "Enable debug logs".
3. Restart the app.
4. Try to reproduce the bug.
5. Return to the same position in settings and copy the crash log to clipboard with the corresponding button.

You cannot use this method to retrieve crash logs that occurred before the debug setting was activated.

This also means that for all version before the (currently upcoming) version 0.6.47, updating via in-app update check will fail, as the apk now has a new name. This means that updating to the latest version has to be done manually with all versions up until 0.6.46.

## Where can find free proxy list?

- https://geonode.com/free-proxy-list
- https://spys.one/en/https-ssl-proxy/