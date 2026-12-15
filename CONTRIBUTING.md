# Contributing

Thanks for your interest in Dream Emulator.

## Before contributing
- Read the README, architecture and roadmap.
- Search existing issues before opening a duplicate.
- Discuss major changes in an issue first.
- Preserve the low-resource and offline-first goals.

## Development
- Python 3.10+
- Tkinter
- Python standard library

Run with `python dream_emulator.py`. Run a syntax check with `python -m compileall -q .`.

## Pull requests
- Keep changes focused and explain the user impact.
- Include tests or reproducible manual verification steps.
- Update documentation when behavior or requirements change.
- Do not claim Android compatibility without testing on a real backend.
- Do not add secrets, personal data, proprietary binaries or unreviewed third-party code.
- Identify new dependencies and their licenses.

Use subprocess argument arrays, timeouts and explicit error handling. Avoid destructive file operations without confirmation.