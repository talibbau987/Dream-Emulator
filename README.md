# Dream Emulator

A lightweight, offline-first Android APK workspace for Windows PCs.

> **Status: Early prototype.** The current application provides a fullscreen desktop interface, local APK inspection and storage, profile settings, and an optional bridge to an already configured Android runtime. It does not yet include or boot a standalone Android operating system.

## Goals
- Keep the desktop shell lightweight for modest Windows PCs.
- Support offline APK inspection and local file management.
- Provide a fullscreen desktop experience with a clear exit path.
- Integrate a real Android runtime only when its lifecycle and compatibility can be verified.
- Adapt future runtime resource use to host capabilities, without an arbitrary fixed RAM ceiling.

## Current status
| Capability | Status |
|---|---|
| Tkinter desktop shell | Implemented |
| APK selection and archive inspection | Basic implementation |
| Local APK storage and profile settings | Implemented |
| ADB / Waydroid bridge | Basic optional integration |
| QEMU Android boot | Not implemented |
| Built-in Android OS/runtime | Not implemented |
| Standalone APK execution on Windows | Not implemented |

APK inspection is heuristic; it is not a complete manifest parser or compatibility guarantee.

## Requirements
- Python 3.10+
- Tkinter
- Windows is the primary desktop target

## Run
```powershell
python dream_emulator.py
```
Or use `launch_dream_emulator.bat` on Windows.

## Documentation
See `docs/` for the architecture, product blueprint, requirements, and roadmap. See `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, and `CODE_OF_CONDUCT.md` for project policies.

## License
No license has been selected yet. All rights remain with the respective copyright holders until a license is added.

Dream Emulator is a work in progress. Implemented features and planned features will be documented separately.