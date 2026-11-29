# Graphite calculator for Android

A keypad-driven graphing calculator that runs fully offline.

## Install on your phone

1. Open the **Releases** page of this repository on your phone and download the newest `Graphite.apk`.
2. Open the downloaded file. If Android asks, allow your browser or Files app to install unknown apps.
3. Tap **Install**. Graphite appears in your app drawer.

To update, install the newer `Graphite.apk` over the old one; your history, lists and colours are kept.

## How it is built

Every push to `main` runs the GitHub Actions workflow in `.github/workflows/build.yml`, which builds the APK and publishes it as a new release. The calculator itself is `app/src/main/assets/index.html`, shown in a full-screen WebView with no internet access.

## Credits

The math italic font used for *x* is KaTeX_Math-Italic from [KaTeX](https://github.com/KaTeX/KaTeX), MIT licence, © Khan Academy and other contributors.
