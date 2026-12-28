<div align="center">

# EION Studios Launcher — Public Releases

**Desktop manager for installing, updating, and uninstalling EION Studios audio plug-ins.**<br>
Native apps for Windows, macOS, and Linux.

[![Latest Release](https://img.shields.io/github/v/release/Issen-Software-Group/EION-Launcher-CICD-RELEASE?label=Latest%20Release&color=0f172a)](../../releases/latest)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%2010%2F11%20%7C%20macOS%2013%2B%20%7C%20Linux-16a34a)](#installers)
[![License](https://img.shields.io/badge/License-Proprietary-64748b)](https://eionstudios.com)

**A product of [EION STUDIOS](https://eionstudios.com)**

</div>

---

## Download

👉 **[Download EION Studios Launcher at plugins.eionstudios.com](https://plugins.eionstudios.com)**

That page always has the current version for your system. The same installers are also attached to this repository's **[GitHub Releases](../../releases/latest)**.

---

## Overview

**EION Studios Launcher** installs, updates, and uninstalls **Boundless**, **RecRoll**, and **FlyVerb** using each product's official signed installer. It signs in to your EION Studios store account via OAuth 2.0 + PKCE in your system browser (never handling passwords), verifies SHA-256 checksums before running any installer, and never forces running DAWs to close.

- **Windows**: native WinUI 3 app (`x64` and `ARM64`).
- **macOS**: native SwiftUI app (Universal 2, `arm64` + `x86_64`).
- **Linux**: native GTK 4 + libadwaita app (`x86_64`) with Polkit privilege elevation for system-wide `.deb`/`.rpm` installs and rootless user installs.

---

## Installers

| Platform | Architecture | Installer | Notes |
|---|---|---|---|
| **Windows 10 / 11** | Universal (`x64` + `ARM64`) | `EION-Studios-Launcher-<version>-Windows-Universal-Installer.exe` | Inno Setup universal installer |
| **macOS 13+** | Universal 2 (`arm64` + `x86_64`) | `EION-Studios-Launcher-<version>-macOS-Universal.dmg` | Drag to `/Applications` |
| **macOS 13+** | Universal 2 (`arm64` + `x86_64`) | `EION-Studios-Launcher-<version>-macOS-Universal.pkg` | Standard macOS installer package |
| **Linux** (Ubuntu, Debian, Mint) | `x86_64` | `eion-launcher_<version>_amd64.deb` | Double-click to install with the Software app |
| **Linux** (Fedora, openSUSE, RHEL) | `x86_64` | `eion-launcher-<version>-1.x86_64.rpm` | Double-click to install |
| **Linux** (any distribution) | `x86_64` | `EION-Studios-Launcher-<version>-x86_64.AppImage` | Portable AppImage |

Every release also carries `release-manifest.json`, which lists each installer with its size and SHA-256. The EION Studios plug-in store reads only that file.

---

## Code Signing, Notarization & Integrity

- **macOS**: signed with an **Apple Developer ID** certificate (Hardened Runtime), notarized by Apple and stapled to both the `.pkg` and the `.dmg`.
- **Windows**: Authenticode-signed with the **EION Studios** Certum code-signing certificate.
- **Linux**: Linux has no central code-signing authority; verify the SHA-256 checksum against `release-manifest.json`.

Check a download against the SHA-256 in the release notes:

```bash
# macOS
shasum -a 256 EION-Studios-Launcher-*-macOS-Universal.*
```

```bash
# Linux
sha256sum eion-launcher* EION-Studios-Launcher-*.AppImage
```

```powershell
# Windows PowerShell
Get-FileHash -Algorithm SHA256 .\EION-Studios-Launcher-*-Windows-Universal-Installer.exe
```

---

## Support

For documentation and technical support, visit **[eionstudios.com](https://eionstudios.com)**.

<div align="center">
<sub>Copyright © 2026 <b>EION STUDIOS</b> (永音). All rights reserved.</sub>
</div>
