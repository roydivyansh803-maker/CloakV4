# Luanti 5.18.1 Android compatibility audit

Status: audit only. This branch is **not** a Luanti 5.18.1 port and must not be labelled or released as 5.18.1 yet.

## Findings

The checked-out engine source identifies itself as 5.12.0 in both:
- `CMakeLists.txt` (`VERSION_MAJOR=5`, `VERSION_MINOR=12`, `VERSION_PATCH=0`)
- `android/build.gradle` (`versionMajor=5`, `versionMinor=12`, `versionPatch=0`)

The Android project currently uses:
- Gradle wrapper 8.7
- Android Gradle Plugin 8.5.1
- Android NDK 27.2.12479018
- compileSdk / targetSdk 34

The upstream Luanti 5.18.1 tag uses:
- Gradle wrapper 9.4.1
- Android Gradle Plugin 9.2.1
- Android NDK 30.0.16248370
- compileSdk / targetSdk 36
- AndroidX AppCompat 1.7.1

These build-tool differences are evidence for a migration plan, not proof that they can safely be copied into this older source tree. Updating only version strings or build tools would not update the engine protocol and may break native builds.

## Safe next steps

1. Port and review the upstream engine changes needed for normal client/server compatibility, using the official Luanti 5.18.1 source as the reference.
2. Keep Android packaging changes separate from engine changes.
3. Build debug APKs for each ABI in CI and test login, world loading, chat, inventory, controls, and reconnect against a test server.
4. Do not advertise the result as 5.18.1 until the engine port and Android build both pass.

This audit intentionally does not modify or document privilege-bypass or exploit functionality.
