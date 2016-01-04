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
[x] wifi lock
[x] cpu lock
[ ] audio focus request
[ ] audio focus change listener
[ ] AUDIO_BECOMING_NOISY intent listener
[ ] notification+controls
[x]     ongoing
[x]     priority
[x]     category
[x]     return to VideoItemDetail page on notification tap
[x]     progress bar
[x]     basic media controls
[ ]         button icons
[x] run in thread
[x] clean up after playback properly
[x] translation strings
[x] listen for completion
[x] lock screen controls
[ ] improve handling of bg playing a video while another is already playing
        5.0+:
[ ]         public-private fields of Notification
       <5.0:
[ ]         implement RemoteControlClient
[ ] 5.0 Expanded view:
[ ]     progress bar
[ ]     video playback & total time


```

A lot of these suggestions are taken from <http://developer.android.com/design/patterns/notifications.html>