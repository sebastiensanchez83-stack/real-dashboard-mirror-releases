# RealDash Mirror

![RealDash Mirror](assets/real-dashboard-mirror-logo-horizontal.png)

Your simracing dashboard, on your phone, tablet, TV or HDMI display.
RealDash Mirror captures a Windows game window and sends selected dashboard
regions to local devices. Three independent crops: Dash, Output 2 and Output 3.

## Download for Windows

- **[Windows Free installer (.exe)](https://github.com/sebastiensanchez83-stack/real-dashboard-mirror-releases/releases/latest/download/RealDashMirror-Free-Setup.exe)** — recommended. Check for updates in the app’s Settings.
- [Windows Free portable ZIPs and release notes](https://github.com/sebastiensanchez83-stack/real-dashboard-mirror-releases/releases/latest)
- [Android Viewer APK](https://github.com/sebastiensanchez83-stack/real-dashboard-mirror-releases/releases/download/v1.0.5-free-beta/RealDashMirrorViewer-V1.0.5-Free-Android-debug.apk)

## Quick start

1. Run the Windows installer and open RealDash Mirror Free from Start. For portable use, extract the SingleFile ZIP and launch DashMirrorOverscan.exe.
2. Open Pitlane and select your running game, or apply a saved car profile.
3. Adjust Area below the screen, then Apply and continue.
4. Frame Dash and any enabled Output 2/3 crops. Network links are shown per output.
   HDMI is optional: enable it and select secondary displays only. The primary
   display is reserved for the game.
5. Confirm crops, then Launch my session. Mini Pin opens automatically when enabled.
6. In Settings, scan the QR or open the displayed LAN URL on your phone or TV.

Browser viewer: `http://<pc-lan-ip>:5055/` on the same LAN.
For TV browsers: `http://<pc-lan-ip>:5055/tv?fps=30&w=1280`.
Use Restore game to return to normal window placement.

## Free and Pro

Free capture is limited to 10 minutes per session. A valid Pro license unlocks
unlimited capture. The Android app and browser pages are viewers only.

## Compatibility

Windows capture, oversized rendering and performance depend on the game and GPU.
Some games do not draw the hidden area even when the window can be resized.
The app does not inject into games or modify EDID or Windows display topology.

## Repository scope

This public repository contains downloads, release notes and user-facing media.
The application source repository remains private.