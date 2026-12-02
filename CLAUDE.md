# sdods-releases

Public download host for the [SDODS](https://sdods.com) desktop app (BDD test automation for UI, API
and hybrid flows). It holds no source: the git tree is only `README.md` and this file, and the
product lives in GitHub releases. It exists because release assets on a private repository are
private too, so download links from sdods.com would fail for every visitor.

## What a release contains

Each desktop version is a GitHub release tagged `desktop-v<version>` (for example `desktop-v0.1.8`)
with:

- macOS: `SDODS-<version>-mac-{arm64,x64}.dmg` and `.zip`
- Windows: `SDODS-Setup-<version>-win-{x64,arm64}.exe` and `SDODS-Setup-<version>-win.exe`
- Linux: `SDODS-<version>-linux-{amd64,arm64}.deb` and `SDODS-<version>-linux-x86_64.AppImage`
- `latest.yml`, `latest-mac.yml`, `latest-linux.yml`, `latest-linux-arm64.yml` (electron-builder
  update metadata)
- `SHA256SUMS.txt`, checked with `sha256sum -c SHA256SUMS.txt --ignore-missing`

## How a release updates it

A new desktop version arrives as a new release and its assets; the git tree does not change. Other
public channels read these releases by name: the Scoop bucket (YarlisAISolutions/scoop-sdods) points
at the Windows installers of a `desktop-v*` release and its `autoupdate` reads `SHA256SUMS.txt`, and
<https://sdods.com/download> links here.

## Never edit by hand

- Release assets, tags or `SHA256SUMS.txt`. Renaming or replacing an asset breaks every manifest and
  link that points at it, and a hand-edited checksum is one nobody verified.
- Do not commit binaries or source to the git tree. Changes here are to `README.md` and this file.

## Traps

- There is no `gh-pages` branch and GitHub Pages is off, so nothing here serves an apt repository.
  The apt setup lines are in the installation guide on docs.sdods.com that the README links.
