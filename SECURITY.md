# Security Policy

Dream Emulator is an early prototype that handles local APK files and may invoke external runtime tools. Treat APKs and runtime environments as untrusted.

## Reporting
Do not publish exploitable vulnerability details in a public issue. Use GitHub private vulnerability reporting if enabled; otherwise contact the repository owner through their GitHub profile. Include impact, reproduction steps, affected commit and environment. Redact personal data.

## Practices
- Never commit passwords, API keys, access tokens or signing keys.
- Treat APK contents and subprocess output as untrusted.
- Review runtime binaries and licenses before bundling.
- Back up important APKs and virtual disks; this project is not a backup utility.