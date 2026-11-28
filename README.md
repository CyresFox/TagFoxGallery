# TagFoxGallery 1.0

TagFoxGallery is a free, portable Windows gallery for images and videos from compatible Booru websites. You can search by tags, mark posts locally, create collections, and download original files. On supported sites, you can also sync favorites with your account.

<img src="screenshots/Screen01.png" alt="TagFoxGallery main window" width="500"> <img src="screenshots/Screen03.png" alt="TagFoxGallery main window" width="500">

## System requirements

- Windows x64. A currently supported version of Windows 11 is recommended.
- Microsoft Edge WebView2 Runtime for the embedded browser and video playback. If it is missing, install the Evergreen Runtime from the [official Microsoft download page](https://developer.microsoft.com/microsoft-edge/webview2/#download-section).
- A writable folder for the app and its local data. Online searches, new downloads, and synchronization require an internet connection.

The portable package includes the .NET runtime.

## Getting started

1. Extract the entire ZIP into its own folder.
2. Run `TagFoxGallery.exe` from the extracted folder. Keep the `App` subfolder next to it.
3. Select a website under **Settings → General**. Use **Manage websites** to add more compatible sites.
4. Enter tags if you want to narrow the results, then choose **Search**. With the default controls, clicking a result opens the original viewer.

Local marks and collections work without an account. To sync favorites, save your API credentials under **Settings → Online favorites** and enable online mode for that site. Review the comparison before confirming. Enabling online mode replaces your local favorites for that site with the favorites from your online account.

## Local data and website connections

The portable edition stores settings, collections, the database, browser data, and the cache in `App\PortableData`. You can choose a destination within that folder for downloads and exports. The app does not send usage data or automatic crash reports to the publisher.

Online requests go directly to the selected website and, when needed, its media servers. Depending on the feature, requests may include search terms, credentials, or browser cookies. The app may also send the configured account name in its User-Agent header. When online mode is active, changes to favorites are sent to your account on the site. Who can see those favorites depends on the site and your account settings.

Close the app before updating it or backing it up. To update, extract the new version into its own folder and copy your existing data folder to `App\PortableData` in the new folder. If you switch computers or Windows accounts, you may need to sign in again or re-enter your API key.

## Use and redistribution

You may download, use, and share the official release free of charge. The safest way to share it is to pass along the original, unmodified ZIP with its notices or to share the official download link. Your own data folder may contain personal information. Leave it out when sharing the app.

Use TagFoxGallery only as permitted by the laws that apply to you. When adding websites or accessing, saving, or sharing their content, follow the sites’ terms of use and respect third-party rights. Bundled third-party components are governed by their own licenses. See `THIRD-PARTY-NOTICES.txt` in the ZIP for details.

## Questions, feedback, and bug reports

Feel free to post in the release thread if you have a question, a suggestion, or a bug to report. I’ll try to help when I can. I can’t promise a reply, a fix, or future updates.

When reporting a bug, include the app version, your Windows version, the steps that led to it, and the exact error message. Remove personal information from screenshots and keep API keys, cookie values, and profile files private.

TagFoxGallery is a hobby project by CyresFox. The app and its fox mascot, Vivzi, were created with AI assistance.
