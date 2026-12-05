# ZTE Control Hybrid — starter project

Android Studio project for a local WebView-based companion app targeting ZTE ZXHN H1601P V9.

## Current scope
- Arabic dashboard UI
- Embedded WebView
- Local router navigation allowlist (192.168.1.1, 192.168.0.1, 192.168.1.254, 192.168.0.254)
- JavaScript and DOM storage enabled for compatibility with router web interfaces
- No credentials are collected or stored by this starter
- No automatic WAN/Wi-Fi writes are implemented yet

## Build
1. Open this folder in Android Studio.
2. Allow Gradle sync and install Android SDK Platform 35 if prompted.
3. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The debug APK will be under `app/build/outputs/apk/debug/`.

## Important
The configured router URL is `http://192.168.1.1/`. Change `routerUrl` in MainActivity.kt and the dashboard links if the router uses another LAN address.

This is a source starter, not a precompiled APK. The actual router-specific integration must be based on observed requests from the exact firmware version.
