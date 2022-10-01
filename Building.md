# Just Build
The NewPipe App can be built using [Android Studio](https://developer.android.com/studio/index.html). For more in-depth install guide use Google.

Once you have installed Android Studio, either fork the repo ([main repo](https://github.com/TeamNewPipe/NewPipe)) if you want to submit your changes as a pull-request later and then clone your fork, or if you just want to read the source, clone the [main repo](https://github.com/TeamNewPipe/NewPipe). Once it's done downloading, go ahead and open it with Android Studio. You can now run it over adb <img src="https://i.imgur.com/3m0T2dS.png" alt="Using The Run Bar In the Top Right" height="20" />, or [build a dev-signed apk](https://stackoverflow.com/a/16709979/4463923). If you get stuck, don't be afraid to take the opportunity to learn some Google-fu, and if you are truly stuck, ask for help on Stack Overflow or from one of the contributors.

## Install Your Build
The project is set up in such a way that the debug APK you build will have a custom package name based on your git branch name. This means that you can safely install your build on your test device without affecting the release build at all.

# Fix A Problem!
Please read the [CONTRIBUTING Guidelines](https://github.com/TeamNewPipe/NewPipe/blob/dev/.github/CONTRIBUTING.md) before you start your next fix/awesome feature!