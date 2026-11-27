# 🧭 Qibla Compass Android

Offline, sensor-fused Qibla compass application for Android combining tilt-compensated rotation vectors with NOAA World Magnetic Model declination correction.

[![Release](https://img.shields.io/github/v/release/Imagiyy/Qibla-Compass-Android?style=for-the-badge&color=15803d)](https://github.com/Imagiyy/Qibla-Compass-Android/releases)
[![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Imagiyy/Qibla-Compass-Android/releases)
[![Mode](https://img.shields.io/badge/Operation-100%25%20Offline-0f766e?style=for-the-badge)](#key-features)
[![License](https://img.shields.io/badge/License-Freeware-475569?style=for-the-badge)](#license--contact)

![Qibla Compass Sensor-Fusion Pipeline](https://github.com/Imagiyy/Qibla-Compass-Android/releases/download/v1.0.0/qibla-hero.png)

---

## ⚡ Quickstart & Releases

Check [GitHub Releases](https://github.com/Imagiyy/Qibla-Compass-Android/releases) for published APK builds *(note: the `v1.0.0` release entry is currently created and awaiting APK upload)*.

<details>
<summary>🛠️ Installation &amp; compass calibration instructions</summary>

1. Download the signed `.apk` from [Releases](https://github.com/Imagiyy/Qibla-Compass-Android/releases) once published.
2. Tap the APK on your Android 7.0+ phone and enable **Install unknown apps** if requested.
3. Grant **Location** permission for initial coordinate acquisition.
4. Perform a **figure-8** motion if the Calibration HUD detects local magnetic interference.

</details>

---

## ✨ Key Features

- **Tilt-Compensated Sensor Fusion:** Uses Android native `Sensor.TYPE_ROTATION_VECTOR` for smooth, accurate heading updates even when tilted.
- **Automatic Orientation Remapping:** Supports portrait, landscape, and reverse orientations cleanly.
- **True-North Geomagnetic Correction:** Applies the NOAA World Magnetic Model to offset local magnetic declination.
- **Battery-Saving Stop-on-Fix:** Suspends GPS hardware immediately once coordinates are locked, while working completely offline afterward.

---

## 📄 License & Contact

**Freeware — All Rights Reserved © 2026 [Imagiyy](https://github.com/Imagiyy).**  
This public repository hosts release builds and user documentation only.

- **Issues & Support:** Open an issue in [Imagiyy/Qibla-Compass-Android/issues](https://github.com/Imagiyy/Qibla-Compass-Android/issues)
- **Direct Contact:** [zuwiabrar@gmail.com](mailto:zuwiabrar@gmail.com)
