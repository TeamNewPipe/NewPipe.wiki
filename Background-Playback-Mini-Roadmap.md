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

###TODO 

* change play-pause button icon based on whether video is paused


* audio focus request
* audio focus change listener
* AUDIO_BECOMING_NOISY intent listener


* improve handling of bg playing a video while another is already playing
* complex video control (seek) using `VideoItemDetailActivity` controls

* 5.0+:
    * public-private fields of Notification
* <5.0:
    - implement RemoteControlClient
    - Expanded view:
        * progress bar
        * video playback & total time


###DONE

* wifi lock
* cpu lock
* ongoing
* priority
* category
* return to VideoItemDetail page on notification tap
* progress bar
* basic media controls
* run in thread
* clean up after playback properly
* translation strings
* listen for completion
* lock screen controls

A lot of these suggestions are taken from <http://developer.android.com/design/patterns/notifications.html>