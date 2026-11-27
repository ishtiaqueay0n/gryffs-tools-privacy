# Gryff's Tools — Privacy Policy

_Last updated: 27 November 2026_

Gryff's Tools ("the app") is an offline toolbox for Android. This policy explains what the app does with your information. The short version: **we collect nothing.** The app has no accounts, no ads, no analytics and no tracking, and it never sends your data to us or to anyone else.

## Data the app uses, and where it stays

Every tool works on your phone. What a tool reads or makes stays on your phone unless you choose to share or export it.

| Tool | Uses | Where it goes |
|---|---|---|
| Image tools, OCR, Background Remove | Photos you pick or take | Processed on the phone. Results are saved as new files in `Pictures/Gryff's Tools` or `Documents/Gryff's Tools`. Originals are never changed. |
| Document Viewer, PDF Editor, Compress PDF, Doc Scanner | Documents you open or scan | Processed on the phone; results saved as new files. |
| GPS Location, Qibla, Compass (true north) | Your location, while the tool is open | Shown on screen only. Points you save stay in the app's own storage. |
| Cellular Signal, Wi-Fi Signal | Network and signal details, nearby Wi-Fi names (Android requires location permission for these) | Shown on screen only. |
| QR Scanner, Magnifier, OCR camera | Camera, while the tool is open | Frames are analysed on the phone and not stored, except photos you choose to keep. Scan history stays in the app. |
| Network Monitor | Data-usage counters per app (only if you grant Usage access), active connections (only with Shizuku, if you set it up) | Shown on screen; exported as CSV only when you tap Export. |
| Packet Capture | Internet traffic of the apps you choose, while you run it (see below) | Recorded on the phone only. |
| Device Info | Model, Android version, battery, storage, sensors | Shown on screen only. |

Settings, favourites, recent tools, QR history and saved GPS points are stored in the app's private storage. Android may include them in your own device backup (Google One / device-to-device transfer), which is controlled by your Google account settings, not by us.

## Packet Capture and the VPN

Packet Capture uses Android's `VpnService` to route the traffic of the apps you choose through Gryff's Tools **on your phone**. The app forwards every connection, unchanged, to the destination the app itself chose. There is no remote VPN server: the VPN begins and ends on your phone.

While it runs, Packet Capture records which apps connect, the domain names and IP addresses they reach, how much data they send and when, and the packets themselves. Unencrypted traffic (such as plain HTTP and DNS lookups) is readable in a recording; HTTPS stays encrypted, and the app does not install certificates or decrypt anything.

The app shows this explanation and asks for your agreement before the first capture, and Android shows its own VPN consent dialog. Capture runs only while you keep it on, with a notification and a Stop button. Recordings stay on the phone until you clear them, and leave the phone only if you export or share them yourself.

This is the only reason the app holds the internet permission. No other part of the app uses the network, and this is enforced when the app is built.

## Third-party components

- **Google ML Kit** (text recognition, barcode scanning, subject segmentation, document scanner) runs on the phone. The text-recognition and barcode models are built into the app. Background removal and the document scanner are provided by Google Play services, which may download their models once. The app removes ML Kit's usage-reporting component, so ML Kit inside the app cannot send usage logs. Google Play services is governed by [Google's Privacy Policy](https://policies.google.com/privacy).
- **Shizuku** (optional, for Network Monitor) is a separate app you install yourself. Gryff's Tools uses it only to read the phone's connection table locally.
- **IP owner and country data** come from DB-IP Lite (db-ip.com, CC BY 4.0), bundled in the app and looked up offline.

## Sharing

We do not sell, share or transfer any data. We never receive any. Files leave your phone only when you use Share or export them to a place you choose.

## Children

The app is not directed at children under 13 and does not knowingly process any child's data. It processes no personal data on any server.

## Your choices

- Deny or revoke any permission in Android Settings; the matching tool shows what it needs and the rest of the app keeps working.
- Stop Packet Capture or Network Monitor at any time from the app or the notification.
- Delete saved files from your gallery or file manager. Uninstalling the app removes everything in its private storage.

## Changes

If this policy changes, the new version will be posted at this address with a new date.

## Contact

Questions: **ishtiaque.hossain.ayon@gmail.com**
