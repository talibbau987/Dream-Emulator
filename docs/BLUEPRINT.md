# Product Blueprint

## Vision
A Windows desktop application that opens into an Android-style workspace, with a real Android runtime behind it rather than a visual mock-up.

## Intended user journey
1. Launch Dream Emulator from Windows.
2. Enter a familiar Android-style home environment.
3. Import an APK from local storage.
4. Install and run supported apps inside the Android guest.
5. Switch between windowed and borderless-fullscreen modes.
6. Shut down the guest and return to Windows.

## Product principles
- Lightweight desktop shell; 4 GB RAM is a recommended design target, not a hard cap.
- Adaptive runtime resource allocation with no artificial maximum RAM ceiling.
- Offline operation after required components are installed.
- Honest runtime status: never represent an APK as running unless the guest confirms it.
- Preserve user data; destructive actions require confirmation.
- Review third-party runtime and image licenses before redistribution.

## Phases
- **Baseline:** preserve and document the supplied Python prototype.
- **Desktop shell:** reliable window modes, navigation, file management, settings and diagnostics.
- **Runtime proof:** select a legally redistributable backend and independently validate boot, install, launch, input, graphics, audio and shutdown.
- **Integrated workspace:** connect the runtime lifecycle to the desktop shell and provide a real Android home screen.
- **Optimization:** adaptive resources, compatibility matrix, packaging, recovery and release process.

The phases above are plans, not claims of implemented functionality.