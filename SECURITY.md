# Security Policy

## Unsigned Prerelease Notice

VLAWMA `v0.1.1` is distributed as an **unsigned internal prerelease**.

- Neither `Vlawma_0.1.1_x64-setup.exe` nor `vlawma.exe` currently carries an Authenticode digital signature.
- Automatic updater artifacts are **not** signed (`updaterSigned: false`).
- Windows Defender SmartScreen may display an *"Unknown publisher"* warning when launching an unsigned executable.

### Safe Verification Recommendations

- Download VLAWMA only from the official distribution repository: `https://github.com/impreseo/vlawma-release/releases`.
- Verify the SHA-256 checksum of every downloaded executable against [SHA256SUMS.txt](SHA256SUMS.txt) or the release notes before running it:
  ```powershell
  Get-FileHash .\Vlawma_0.1.1_x64-setup.exe -Algorithm SHA256
  ```
- **Do not** disable Windows Defender, SmartScreen globally, or third-party antivirus software to run VLAWMA.

## Reporting a Vulnerability

If you discover a security issue in VLAWMA, please open a report at:

**https://github.com/impreseo/vlawma-release/issues**

When reporting:
- Describe the issue and steps to reproduce.
- Include the VLAWMA version (`v0.1.1`) and Windows version.
- **Never** include API keys, passwords, private certificates, or personal database files in public issues.

## Local-First Privacy

VLAWMA does not include an external telemetry subsystem. Your conversations, projects, settings, and SQLite database remain locally on your device (`%APPDATA%\vlawma\data\vlawma.sqlite`).
