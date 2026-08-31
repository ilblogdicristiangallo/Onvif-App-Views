# Onvif App Views

ONVIF IP Camera Viewer for Android TV, Fire TV, Google TV and Android phones/tablets.  
Auto-discover cameras on your local network and stream RTSP live video. No cloud, no account.

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android%20TV%20%7C%20Fire%20TV%20%7C%20Google%20TV%20%7C%20Android-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Protocol-ONVIF%20%7C%20RTSP-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-purple?style=for-the-badge" />
</p>

## Description

**Onvif App Views** is a free and open-source IP camera viewer for:

- Android TV / Google TV
- Amazon Fire TV devices
- Android phones and tablets

It discovers ONVIF cameras on the local network and plays live video streams via RTSP using a native player.

No cloud. No subscription. No account required.  
All data stays on your device.

## Features

- ONVIF camera discovery on the local network
- RTSP live streaming (native player based on LibVLC)
- Multi-camera switching (player supports D-pad left/right)
- Multi-view grid mode
- Local storage (SQLite) for cameras and credentials
- Camera rename and quick access to recent cameras
- Italian and English UI
- Works on TV devices with remote control / D-pad

## Supported devices

| Device | Support |
|-------:|:-------|
| Android TV | Yes |
| Google TV | Yes |
| Amazon Fire TV Stick / Cube | Yes |
| Android phones | Yes |
| Android tablets | Yes |

## Supported cameras

Any camera that supports ONVIF/RTSP should work. Common brands include Hikvision, Dahua, IMOU, Reolink, EZVIZ, Axis, TP-Link Tapo, Foscam, Amcrest, Uniview, and many others.

Notes:
- Some brands (for example IMOU) require enabling ONVIF from the vendor app before discovery works.
- If a stream cannot be decoded (H.265/HEVC or very high bitrate), reduce resolution/bitrate or switch to H.264 from the camera settings.

## Privacy

- No cloud connection is required.
- No account is required.
- Camera data and credentials are stored locally on the device.
- The app only communicates with your cameras on your local network (and the RTSP endpoint you provide).

## Installation

### Google Play / Amazon Appstore

- **Google Play (Android 7+)**:  
  https://play.google.com/store/apps/details?id=com.onvifviewer.onvif_app_views

- **Amazon Appstore**:  
  https://www.amazon.it/Cristian-Gallo-Onvif-App-Views/dp/B0H7Z2Y11Z

### GitHub Releases (APK)

- **GitHub Releases (Android 5+)**:  
  https://github.com/ilblogdicristiangallo/Onvif-App-Views/releases/tag/onvif%2Cwebcam%2Ccamera%2Candroid%2Candroidtv

## Android version / minSdk notes

- **Play Store build:** Android **7+** (minSdk 24)
- **GitHub APK build (legacy):** Android **5+** (minSdk 21)

## Build from source

- **Source code:**  
  https://github.com/ilblogdicristiangallo/Onvif-App-Views

- **All versions (Android 5+ APK):**  
  https://github.com/ilblogdicristiangallo/Onvif-App-Views/releases/tag/onvif%2Cwebcam%2Ccamera%2Candroid%2Candroidtv
