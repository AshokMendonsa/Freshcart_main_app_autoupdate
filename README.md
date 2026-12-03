<div align="center">

# FreshCart Main App - OTA Distribution

APK hosting repository for in-app updates in the FreshCart Main App (`com.example.freshcart`).

[![Source Repo](https://img.shields.io/badge/Source-freshcart--android--suite-16A34A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AshokMendonsa/freshcart-android-suite)
[![Android](https://img.shields.io/badge/Package-com.example.freshcart-3DDC84?style=for-the-badge&logo=android&logoColor=black)](https://github.com/AshokMendonsa/freshcart-android-suite)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

</div>

---

## Purpose

This repository acts as the binary distribution endpoint for `FreshCart-Main_v16.0_debug.apk`. The client app checks Firestore `config/app_updates` via [`AppUpdateManager.java`](https://github.com/AshokMendonsa/freshcart-android-suite/blob/main/FreshCart_Main_app/app/src/main/java/com/example/freshcart/utils/AppUpdateManager.java) and downloads newer builds using Android's `DownloadManager` and `FileProvider`.

For full Android source code, architecture diagrams, screenshots, and CI builds, see **[freshcart-android-suite](https://github.com/AshokMendonsa/freshcart-android-suite)**.