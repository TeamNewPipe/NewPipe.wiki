1. Media playback on `IntentService`'s worker thread
    - wifilock/wakelock
    - requires `INTERNET` permission,
    - wakelock permission too
2. Material Notification-based playback controls
    - running in foreground - calls `startForeground()`
    - uses category `CATEGORY_TRANSPORT` (I think?)
    - classed as a `LOW` priority notification in material notification design
3. Listen for changes in audio focus

thought the following would be parsed by GFM, but nevermind.
```
[ ] wifi lock
[ ] cpu lock
[ ] audio focus request
[ ] audio focus change listener
[ ] AUDIO_BECOMING_NOISY intent listener
[ ]  
[ ] notification+controls
[x]     ongoing
[x]     priority
[x]     category
[ ]     navigation behaviour - Return to corresponding `VideoItemDetailAcitivity` on notification
[x]     progress bar
[ ]     media controls
[ ]         button icons
[x] run in thread
[ ] clean up after playback properly
[ ] translation strings
[ ] listen for completion
[ ] lock screen controls
        5.0+:
[ ]         public-private fields of Notification
        <5.0:
[ ]         implement RemoteControlClient
```

A lot of these suggestions are taken from <http://developer.android.com/design/patterns/notifications.html>