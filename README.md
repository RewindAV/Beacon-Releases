# Beacon downloads

Signed builds of **Beacon** (formerly PerfectCue Viewer) by RewindAV / Jip Postma. Beacon shows presenter clicks (DSAN PerfectCue, Interspace and other clickers) fullscreen, passes them on to other machines over the network, and drives PowerPoint, Keynote, QLab and media servers there. The source code is private; this repository only holds the releases.

Download the newest version under [Releases](https://github.com/RewindAV/Beacon-Releases/releases/latest):

- **Mac:** unzip and drag **Beacon.app** to a folder of your choice. The app is not notarized: the first time, right-click it and choose **Open**.
- **Windows:** a single exe, no installer. It uses Microsoft Edge WebView2, which is part of Windows 10 and 11. Windows may warn the first time because the exe is not code-signed.

Installed copies find new versions themselves (App → Check for updates). Every release contains `latest.json`, signed with the RewindAV release key; the app only installs a download whose signature, size and SHA-256 match.

Remote control (Bitfocus Companion and others): see [API.md](API.md).
