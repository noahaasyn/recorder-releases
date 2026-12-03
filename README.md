# Recorder downloads

This page only holds the finished Mac app and its update list. There is no code here.

## Install

Newest version: **0.1 (build 80)**

1. Download **[Recorder-80.zip](https://raw.githubusercontent.com/noahaasyn/recorder-releases/main/Recorder-80.zip)**.
2. Double-click it to unzip, then drag the app into **Applications**.
3. Open **Terminal** and run this once, so macOS lets the app open (it's not yet checked by Apple):
   ```
   xattr -dr com.apple.quarantine "/Applications/Aasyn Recorder.app"
   ```
   Then open the app from Applications.
4. Allow screen, camera and microphone access when asked.

After that the app checks for updates by itself and asks before installing. You can also use **Check for Updates…** in the app menu.

Needs macOS 15 or newer on an Apple silicon Mac (M1 or later).
