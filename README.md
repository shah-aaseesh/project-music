# Project Music

A YouTube Music client for Android. Modified by Aashish Shah.

Project Music is a modified version of [Metrolist](https://github.com/MetrolistGroup/Metrolist) 14.0.1, made by MetrolistGroup and its contributors. It is not affiliated with or supported by them.

## Install

You need Android 7 or newer.

1. On your phone, open [Releases](https://github.com/shah-aaseesh/project-music/releases) and download the `Project-Music` APK.
2. Open the downloaded file. If Android asks, allow your browser to install unknown apps.
3. Tap **Install**.

It installs as a separate app, so it can sit next to Metrolist. It does not update itself: new versions are posted on the Releases page.

## What is different from Metrolist

- New name, package ID (`com.projectmusic.app`) and storage folders
- New credits page
- No built-in updater and no Sentry crash reporting
- Last.fm is not set up in the current build, because it needs its own API key

Using the app to access YouTube Music may violate YouTube's Terms of Service. You use it at your own risk.

## Build

Every push to `main` builds an unsigned APK with [GitHub Actions](.github/workflows/build-apk.yml). To build it yourself:

```
git clone --recurse-submodules https://github.com/shah-aaseesh/project-music
cd project-music
./gradlew :androidApp:assembleIzzy
```

## License

[GPL-3.0](LICENSE), the same as Metrolist. The git history lists the original authors.
