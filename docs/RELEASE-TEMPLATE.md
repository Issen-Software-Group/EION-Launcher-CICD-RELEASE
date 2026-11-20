# EION Studios Launcher Release Template

Before publishing a release, verify the folder to upload:

```bash
./scripts/verify_public_payload.sh <release-files-dir>
```

That checks the filenames, that `release-manifest.json` (generated in the
private `EION-STUDIOS-PLUGIN-LAUNCHER` repository with
`python3 tools/make_release_manifest.py --dist <dir>`) is present, and that
every installer's size and SHA-256 matches it.

Use the tag `<VERSION>` (for example `1.0.0`) and paste the block below as
the release description. Remove any platform section whose installer is not
attached to this release.

````markdown
## Downloads

### macOS 13+ (Apple Silicon & Intel — Universal 2)

- **`EION-Studios-Launcher-<VERSION>-macOS-Universal.dmg`**
  - **SHA-256**: `<SHA256_MACOS_DMG>`
  - Drag **EION Studios Launcher** to Applications.
  - Signed with Apple Developer ID, notarized and stapled by Apple.
- **`EION-Studios-Launcher-<VERSION>-macOS-Universal.pkg`**
  - **SHA-256**: `<SHA256_MACOS_PKG>`
  - Standard macOS installer package into `/Applications`.

### Windows 10 / 11 (x64 and ARM64)

- **`EION-Studios-Launcher-<VERSION>-Windows-Universal-Installer.exe`**
  - **SHA-256**: `<SHA256_WINDOWS_EXE>`
  - Installs the native WinUI 3 application for x64 or ARM64 automatically.

### Linux (x86-64, GTK 4 / libadwaita)

- **`eion-launcher_<VERSION>_amd64.deb`** (Ubuntu, Debian, Mint, Pop!_OS): double-click to install.
  - **SHA-256**: `<SHA256_LINUX_DEB>`
- **`eion-launcher-<VERSION>-1.x86_64.rpm`** (Fedora, openSUSE, RHEL): double-click to install.
  - **SHA-256**: `<SHA256_LINUX_RPM>`
- **`EION-Studios-Launcher-<VERSION>-x86_64.AppImage`** (any distribution): mark executable and run.
  - **SHA-256**: `<SHA256_LINUX_APPIMAGE>`

## Code signing

- **macOS**: Apple Developer ID (`Juan Gallego - D7V3TP96W4`), Hardened Runtime, notarized and stapled.
- **Windows**: Authenticode-signed with Certum code-signing certificate.
- **Linux**: Check the SHA-256 above against `release-manifest.json`.

## Changes

### New
- <Highlight 1>

### Fixes
- <Fix 1>
````
