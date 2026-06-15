# RTSP IP Cam Viewer

IP camera viewer for vintage Amazon Kindle Fire 5 tablets.

Turn your old Kindle Fire into a dedicated RTSP camera monitor for home surveillance systems, DVRs, and IP cameras.

<img width="1346" height="888" alt="RTSP IP Cam Viewer" src="https://github.com/user-attachments/assets/bce74577-0155-4983-a500-faedb86ec255" />

## Features

* Designed for Amazon Kindle Fire 5 (Android 5.1)
* Supports up to 8 RTSP cameras
* Optimized for H.264 and H.265 DVR streams
* Landscape mode interface
* Automatic reconnection after signal loss
* Low-bandwidth WiFi mode
* Connection debugging mode
* Full-screen camera viewer
* Simple touch-based configuration

## Installation

### Enable Developer Options

1. Open **Settings**
2. Select **About**
3. Tap the **Serial Number** 7 times
4. Enable **Apps from Unknown Sources**

### Install the Application

1. Download the APK
2. Transfer it to the Kindle using a USB cable or web download
3. Install the APK
4. Launch the application

## Configuration

Press and hold anywhere on the screen for **3 seconds** to open the configuration page.

The configuration screen allows you to set:

* RTSP port
* Username
* Password
* Connection timeout
* Camera URLs (up to 8 cameras)
* Debug mode
* Low-quality WiFi mode

## RTSP URL Examples

Camera 1

```text
rtsp://admin:PASS@192.168.1.10:80/ch0_0.264
```

Camera 2

```text
rtsp://admin:PASS@192.168.1.10:80/ch1_0.264
```

## Tested Hardware

* Amazon Kindle Fire 5 (5th Generation)
* K8210-3WS DVR
* Generic RTSP-compatible DVRs and IP cameras

## Notes

Some DVRs expose RTSP streams on port 80 instead of the standard RTSP port 554.

Certain DVRs may advertise `.264` streams while actually delivering H.265 video.

## Why?

Millions of perfectly functional Android tablets have been abandoned due to discontinued software support. This project gives old Kindle Fire devices a second life as dedicated security camera monitors.

## Author

Roni Bandini

June 2026



