<p align="center">
  <img src="assets/hyperox.png" alt="HyperOx" width="120">
</p>

<h1 align="center">HyperOx core</h1>

<p align="center">
  <b>The background engine of HyperOx.</b><br>
  It keeps every agent terminal alive, even when the HyperOx window is closed, and powers phone and Telegram control and connections to other machines.
</p>

<p align="center">
  <a href="https://github.com/buckleson/h0x-ADE-Releases"><b>HyperOx app</b></a> ·
  <a href="https://www.pavii.tech/products/dev-tools/docs/"><b>Documentation</b></a> ·
  <a href="https://pavii.tech"><b>Pavii</b></a> ·
  <a href="https://buckleson.com"><b>Buckleson</b></a> ·
  <a href="https://github.com/buckleson/h0x-ADE-Core-Releases/releases"><b>All releases</b></a>
</p>

---

## Do I need to download this?

Usually not. The HyperOx app installs the core for you on its first start and keeps it up to date automatically. This page holds the signed core files the app downloads, and the release notes for each version.

## Files in each release

| File | For |
|---|---|
| `h0x-core-windows-x86_64.zip` | Windows (x86-64) |
| `h0x-core-macos-aarch64.tar.gz` | macOS (Apple Silicon) |
| `h0x-core-macos-x86_64.tar.gz` | macOS (Intel) |
| `h0x-core-linux-x86_64.tar.gz` | Linux (x86-64) |
| `h0x-core-linux-aarch64.tar.gz` | Linux (ARM64) |
| `install.ps1`, `install.sh` | Installers used by the app |
| `latest.json`, `manifest.json` | Version information read by the updater |

Every file comes with a `.minisig` signature. HyperOx checks the signature and the SHA-256 checksum of every file before it installs anything.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
