# Micara Public Releases

Public binary download repository for **Micara Chat** (`macOS`, `Windows`, `Android`, and `Linux`).

- **Latest Release:** https://github.com/anggun-indra/micara-releases/releases/latest
- **All Releases:** https://github.com/anggun-indra/micara-releases/releases

## Artifacts Included per Release

| Platform | File | Notes |
|---|---|---|
| macOS (Universal) | `Micara-macos.dmg` / `Micara-macos.zip` | Drag `Micara.app` to Applications |
| Windows x64 | `Micara-windows-x64.zip` | Extract and run `Micara.exe` |
| Android (ARM64) | `Micara-android-arm64.apk` | Recommended for modern Android devices |
| Android (Universal) | `Micara-android-universal.apk` | All ABIs (`armeabi-v7a`, `arm64-v8a`, `x86_64`) |
| Linux x64 | `Micara-linux-x64.tar.gz` | Extract bundle and run binary inside |
| Checksums | `SHA256SUMS.txt` | Verify integrity before installing |

## Verifying Downloads

```bash
sha256sum -c SHA256SUMS.txt
# macOS:
shasum -a 256 -c SHA256SUMS.txt
```
