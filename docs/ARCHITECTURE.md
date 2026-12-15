# Architecture

## Current prototype
The supplied application is a Python/Tkinter desktop program using the Python standard library.

- `dream_emulator.py`: desktop UI, APK selection and user interactions.
- `apk_parser.py`: ZIP/APK archive inspection and heuristic metadata extraction.
- `config_manager.py`: local profile and saved-APK configuration.
- `runtime_bridge.py`: optional detection and invocation of external runtime tools.
- `launch_dream_emulator.bat` / `.sh`: launch helpers.

## Current limitations
The APK parser is not a complete Android binary XML parser. Runtime detection is not runtime boot. QEMU is detected but no Android machine configuration, image lifecycle, guest communication, graphics integration or boot process is implemented. Actual execution depends on a separately installed and configured compatible runtime.

## Planned separation
- **Desktop shell:** navigation, window modes, input and accessibility.
- **APK manager:** import, validation, metadata, install state and launch requests.
- **Runtime manager:** backend discovery, configuration, boot, readiness, shutdown and recovery.
- **Android guest:** supported Android image/runtime with a documented licensing path.
- **Resource controller:** adaptive CPU, memory and graphics settings.
- **Diagnostics:** local logs and user-controlled troubleshooting export.

## Engineering boundaries
- Do not report an app as running merely because it was selected or parsed.
- Treat APK contents and subprocess output as untrusted.
- Use subprocess argument arrays, timeouts and explicit error handling.
- Never silently overwrite or delete APKs, profiles or virtual disks.
- Keep long-running runtime operations off the UI thread.