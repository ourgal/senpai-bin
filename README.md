# senpai-bin

Pre-built binaries of [senpai](https://github.com/delthas/senpai), a terminal IRC client, for Windows, macOS and Linux.

Upstream is hosted on sourcehut, which is not reachable from everywhere. This repo builds from upstream's official GitHub mirror (`delthas/senpai`) at tag `v0.5.0` and republishes the binaries under a stable `latest` release. Rebuilds run weekly and can be triggered from the Actions tab.

To bump the upstream version, change `SENPAI_REF` in `.github/workflows/build.yml`.

## Download

| OS / architecture | Asset |
| --- | --- |
| Windows x86-64 | `senpai-x86_64-windows.exe` |
| macOS x86-64 (Intel) | `senpai-x86_64-macos` |
| macOS ARM64 (Apple Silicon) | `senpai-aarch64-macos` |
| Linux x86-64 | `senpai-x86_64-linux` |

Direct URL pattern:

```
https://github.com/ourgal/senpai-bin/releases/latest/download/<asset>
```

Example:

```sh
curl -fsSL -o senpai \
  https://github.com/ourgal/senpai-bin/releases/latest/download/senpai-x86_64-linux
chmod +x senpai
```

## Notes

- These are plain Go binaries with CGO disabled; no runtime dependencies.
- Senpai is designed to work with an IRC bouncer (Soju, ZNC) using IRCv3 chathistory.
- On first run it opens a configuration assistant.
- `-version` prints the upstream tag the binary was built from.
