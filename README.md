# MAZ PC Engine — Prototype V0.1

This is an Android-native device profiler and graphics-context smoke test. It is **not** a PC-game emulator and does not run GTA V.

## What it does
- Reads Android model, OS version, supported CPU ABIs and processor count.
- Reports total and currently available system RAM.
- Creates an OpenGL ES 2.0 context and reports GPU renderer/vendor/version.
- Clearly lists engine subsystems that are not implemented yet.

## Build
1. Install Android Studio and Android SDK Platform 35.
2. Open this folder in Android Studio.
3. Use JDK 17 and allow Gradle sync.
4. Connect an Android phone with USB debugging enabled.
5. Press Run.

## Architecture roadmap
1. Device profiler (included).
2. Native C/C++ core using Android NDK and CMake.
3. Research x86/x64 guest instruction translation to ARM64.
4. Windows API compatibility environment.
5. Graphics translation for supported DirectX/OpenGL workloads.
6. Input, audio, storage, lifecycle and per-game compatibility testing.

CPU translation alone is not enough: Windows games also depend on operating-system APIs, graphics, audio, storage, drivers and sometimes DRM/anti-cheat. No game should be marked supported until tested on real hardware.

## First test
Run the app and send the DEVICE PROFILE and GRAPHICS sections (or a screenshot). GPU renderer and CPU ABI are important for choosing the next backend.
