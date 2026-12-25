# TITAN releases

Installers for TITAN, the Windows PC optimizer sold by Daqueece. This repository holds installers and release files only. The source code is private.

## Install

1. Download `TITAN-Setup-<version>.exe` from the [latest release](../../releases/latest).
2. Optional: compare the file with `SHA256SUMS.txt`. In PowerShell: `Get-FileHash .\TITAN-Setup-<version>.exe -Algorithm SHA256`
3. Run the installer. It is not code-signed yet, so Windows SmartScreen may show an "unknown publisher" warning.

TITAN stays locked until it is activated with a license key. Each key works on one PC, and Daqueece approves every activation.
Buy a key or get help: https://discord.gg/c9fmk3ErJV

## Updates

TITAN checks for updates by itself. It only downloads installers from this repository, and only after it has checked the signed update notice from the Daqueece license server and the file's SHA-256. It asks you before installing anything.
