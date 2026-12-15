# Requirements

## Current prototype
- Python 3.10+ and Tkinter.
- Desktop UI with APK selection.
- Basic offline APK archive inspection.
- Local saved APK storage and profile settings.
- Optional detection/bridge to external ADB, QEMU and Waydroid tools.
- Windows is the primary desktop target; other launch paths require validation.

## Product targets — not yet implemented
- Packaged Windows desktop application.
- Windowed, maximized and borderless-fullscreen modes.
- Integrated Android runtime boot, readiness, install, launch, stop and recovery.
- Android-style home screen and app navigation.
- APK execution inside the guest.
- In-environment shutdown control.
- Offline operation after setup.
- Adaptive resource allocation; 4 GB RAM is a recommended target, not an artificial maximum.

## Quality attributes
- Clear and truthful runtime status.
- Safe local file handling.
- Responsive behavior on modest hardware.
- No unnecessary network calls or background services.
- Reproducible builds, automated checks and documented compatibility.

Compatibility claims must be based on reproducible tests recording Windows version, CPU, GPU, RAM, backend, Android version and APK result.