# O2I Bluetooth Attendance

An Android app that records office attendance over Bluetooth. An admin phone at the gate scans for nearby employee devices, logs arrivals and exits, and builds monthly attendance reports for Excel.

## Features

- **Gate radar:** scans for Bluetooth and BLE signals and ignores devices below a configurable signal strength
- **Employee matching:** identifies people by Bluetooth address, device name or a broadcast BLE pass
- **Arrival and exit logging:** flags late arrivals against each employee's shift and calculates worked hours and overtime
- **Manual entries:** lets an admin add or remove attendance logs
- **Reports:** exports monthly attendance as an Excel workbook or CSV file
- **Employee roster:** stores departments, shift times and linked devices on the phone

## Tech stack

Kotlin, Jetpack Compose, Room, Kotlin Coroutines and Flow, Android Bluetooth LE APIs

## Build

Requires JDK 21 and the Android SDK. The app supports Android 7.0 (API 24) and later.

```bash
./gradlew assembleDebug
```

Debug builds are signed with `debug.keystore` in the project root, which is not included in this repository.

## Permissions

The app needs Bluetooth scan, connect and advertise permissions. Android 11 and earlier also require location permission for Bluetooth discovery.
