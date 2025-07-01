```
[8524:0701/013351.228:ERROR:CONSOLE(1)] "Uncaught (in promise) TypeError: Failed to fetch", source: devtools://devtools/bundled/panels/elements/elements.js (1)
```
This is a known bug but does not affect functionality

```
Skip checkForUpdates because application is not packed and dev update config is not forced
checkForUpdatesAndNotify called, downloadPromise is null
```
Literally just means that there's an issue finding updates from GitHub, doesn't affect functionality

```
Cannot create symbolic link
```
Windows permission issue, just run as admin