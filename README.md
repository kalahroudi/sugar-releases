# Sugar releases

Signed builds of Sugar.app, used by the app's built-in updater. The source code is private; this repository hosts release binaries only.

## Install

1. Download `Sugar.app.tar.gz` from the [latest release](https://github.com/kalahroudi/sugar-releases/releases/latest).
2. Extract it and move `Sugar.app` to `/Applications`.
3. Sugar is not code-signed by Apple yet, so on first launch right-click the app and choose **Open**.

After that, Sugar checks this repository for updates and installs them from Settings → Updates. Every update is verified against the app's built-in signing key before it is installed.

Requires an Apple Silicon Mac.
