# SafeGuard Android — Mobile-friendly cloud build starter

Kotlin + Jetpack Compose starter project.

## Build APK without a PC (using GitHub Actions)
You still need a free GitHub account and a browser on your phone. The APK is built on GitHub's cloud machines, not on your phone.

1. Extract this ZIP using your phone's Files app.
2. In your browser, sign in to GitHub and create a **public or private repository** named `SafeGuard`.
3. Upload the extracted project contents to the repository root. Make sure `app/`, `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`, and `.github/` are at the repository root (do not upload the outer containing folder).
4. Open the repository's **Actions** tab.
5. Select **Build SafeGuard APK**, then **Run workflow** (or wait for the first push build).
6. When the run completes successfully, open it and download the `SafeGuard-debug-apk` artifact.
7. Extract the downloaded artifact ZIP on your phone and tap `app-debug.apk` to install. Android may ask you to allow installs from that browser or file manager.

## Current feature status
- Dark dashboard and mode selector.
- Local guardian PIN setup with encrypted local storage.
- This is still a UI/security-storage starter, **not a website blocker**.

## Critical safety limitation
The current build does not include DNS filtering, an Android VPN tunnel, remote guardian service, or device-owner management. Do not rely on it to block adult websites. The PIN is not a system-level lock and cannot stop uninstalling, clearing app data, using another VPN/browser, or factory reset.

A real release requires a reviewed filtering provider, a correctly implemented and tested Android `VpnService` (including IPv4/IPv6, UDP/TCP DNS, DoH/DoT bypass handling and fail-closed behavior), a secure remote guardian backend with authenticated pairing, and real-device testing. Remote guardian control is not implemented in this starter.
