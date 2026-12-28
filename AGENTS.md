# Notes for AI agents working in this repository

## What this repository is

The **public release repository** of **EION Studios Launcher**. It holds the
README, the release-notes template, the `release-manifest.json` check and the
installers uploaded by hand to GitHub Releases. **It contains no application
code, no packaging code and no build pipeline.**

It follows the same layout and workflow as `Boundless-CICD-RELEASE`,
`RecRoll-CICD-RELEASE` and `FlyVerb-CICD-RELEASE`. `.github/CODEOWNERS`,
`.github/workflows/release-manifest.yml`, `scripts/guard_no_source.sh`,
`scripts/verify_release_manifest.py`, `.gitignore` and `.gitattributes` are
shared byte for byte. Work directly on `main`; this repository uses no
branches.

```
.github/CODEOWNERS
.github/workflows/release-manifest.yml   the only workflow
docs/RELEASE-TEMPLATE.md
scripts/product.env
scripts/guard_no_source.sh
scripts/verify_public_payload.sh
scripts/verify_release_manifest.py
AGENTS.md  README.md  .gitignore  .gitattributes
```

## The layout rule

**Never add application or packaging code here**, nor any build or release
automation that reaches private repositories, nor any secret, encrypted or not.
That includes `.cpp`, `.h`, `.mm`, `.swift`, `.cs`, `CMakeLists.txt`, `.cmake`,
`.iss`, `.wxs`, project files, `src/`, `Source/`, `resources/`, `packaging/`,
`installer/`, `libs/`, and any certificate, key or `.enc` file.

`scripts/guard_no_source.sh` enforces this. Run it before you commit.

## Release model

Releases are built, signed and notarized locally on dedicated Windows, macOS
and Linux machines from the private `EION-STUDIOS-PLUGIN-LAUNCHER` repository,
then uploaded by hand.

1. **Installer names**:

   | Platform | File |
   |---|---|
   | Windows, x64 + ARM64 | `EION-Studios-Launcher-<version>-Windows-Universal-Installer.exe` |
   | macOS, Universal 2 (DMG) | `EION-Studios-Launcher-<version>-macOS-Universal.dmg` |
   | macOS, Universal 2 (PKG) | `EION-Studios-Launcher-<version>-macOS-Universal.pkg` |
   | Linux x86-64, Debian / Ubuntu | `eion-studios-launcher_<version>_amd64.deb` |
   | Linux x86-64, Fedora / openSUSE / RHEL | `eion-studios-launcher-<version>-1.x86_64.rpm` |
   | Linux x86-64, any distribution | `EION-Studios-Launcher-<version>-x86_64.AppImage` |
   | Linux x86-64, Flatpak bundle (extra) | `EION-Studios-Launcher-<version>-x86_64.flatpak` |
   | AppImage delta updates (extra) | `EION-Studios-Launcher-<version>-x86_64.AppImage.zsync` |

   The two extras are listed in the manifest's `extras`, never in `artifacts`
   (every Launcher parses an artifact's `kind` strictly).

2. **Every release has `release-manifest.json` next to the installers**,
   generated in `EION-STUDIOS-PLUGIN-LAUNCHER` with
   `python3 tools/make_release_manifest.py --dist <folder>`. Never write or
   edit it by hand.

3. **Verify the folder before uploading**:

   ```bash
   ./scripts/verify_public_payload.sh <release-files-dir>
   ```

4. The tag is the version (`1.0.0`, or `v1.0.0`) and must equal the
   manifest's `version`. Use `docs/RELEASE-TEMPLATE.md` for the notes.

5. **When the installers of a published release change** (a platform added
   later, an installer replaced), regenerate the manifest in
   `EION-STUDIOS-PLUGIN-LAUNCHER` (`--merge` with the attached copy keeps the
   other platforms) and upload it with the installer:

   ```bash
   source scripts/product.env
   ./scripts/verify_public_payload.sh <folder-with-new-installer-and-manifest> --adding
   gh release upload <tag> <new installer> <folder>/release-manifest.json --clobber
   python3 scripts/verify_release_manifest.py --github <tag> --repo Issen-Software-Group/EION-Launcher-CICD-RELEASE --product "$PRODUCT_ID"
   ```

## Who reads `release-manifest.json`

- **The plug-in store** (`plugins.eionstudios.com`) reads the platforms and
  each installer's size and SHA-256 from it. Configure the Launcher product in
  the store with **GitHub release repository** =
  `Issen-Software-Group/EION-Launcher-CICD-RELEASE`, **Downloads require a license** =
  `false`, and **Show in the Launcher** = `false`.

`.github/workflows/release-manifest.yml` re-checks every release when it is
published or edited, and prunes older releases once a new release passes.

## Testing a change

```bash
./scripts/guard_no_source.sh
python3 -m py_compile scripts/*.py
for f in scripts/*.sh; do bash -n "$f"; done
```
