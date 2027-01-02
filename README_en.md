# Jenision's Scoop Bucket

[简体中文](./README.md) | **English**

[![Tests](https://github.com/Jenision/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Jenision/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/Jenision/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/Jenision/scoop-bucket/actions/workflows/excavator.yml)

Personal [Scoop](https://scoop.sh) bucket maintained by [Jenision](https://github.com/Jenision).

## Usage

Add the bucket and install an app:

```pwsh
scoop bucket add addons https://github.com/Jenision/scoop-bucket
scoop install addons/<manifest>
```

## Available Apps

| Manifest | Description | Homepage |
| --- | --- | --- |
| `animeko` | All-in-one anime tracking and streaming platform with danmaku support | <https://animeko.org> |
| `aseprite` | Animated sprite editor & pixel art tool (personal private build) | <https://www.aseprite.org/> |
| `kazumi` | Rule-based anime streaming app with danmaku and real-time super-resolution | <https://github.com/Predidit/Kazumi> |
| `nsgmanager` | FFHOME Nintendo Switch Game Manager for organizing Switch game files | <https://github.com/ffhome/NSGManager> |
| `steamcloudfilemanager` | Cross-platform GUI for managing Steam Cloud saves | <https://github.com/Fldicoahkiin/SteamCloudFileManager> |
| `xboxdownload` | Xbox Download Assistant with multi-platform download acceleration and Steam/GitHub access fixes | <https://github.com/skydevil88/XboxDownload> |

> Note: `aseprite` downloads a personal build from the private repository `Jenision/aseprite-build` and is only usable with GitHub access to that repository (via an authenticated `gh` CLI, `SCOOP_GITHUB_TOKEN` / `GITHUB_TOKEN`, or Git Credential Manager).

## Contributing

To add or update a manifest, copy `bucket/app-name.json.template` to `bucket/<app-name>.json` and follow the [Scoop App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) guidelines.
