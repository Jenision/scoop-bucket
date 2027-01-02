# Jenision 的 Scoop Bucket

**简体中文** | [English](./README_en.md)

[![Tests](https://github.com/Jenision/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Jenision/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/Jenision/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/Jenision/scoop-bucket/actions/workflows/excavator.yml)

由 [Jenision](https://github.com/Jenision) 维护的个人 [Scoop](https://scoop.sh) 软件源（Bucket）。

## 使用方法

添加本 Bucket 并安装应用：

```pwsh
scoop bucket add addons https://github.com/Jenision/scoop-bucket
scoop install addons/<manifest>
```

## 应用列表

| Manifest | 简介 | 主页 |
| --- | --- | --- |
| `animeko` | 集找番、追番、看番的一站式弹幕追番平台 | <https://animeko.org> |
| `aseprite` | 像素画与精灵动画编辑器（个人私有仓库构建版） | <https://www.aseprite.org/> |
| `kazumi` | 基于自定义规则的番剧采集 APP，支持流媒体在线观看、弹幕与实时超分辨率 | <https://github.com/Predidit/Kazumi> |
| `nsgmanager` | FFHOME Nintendo Switch Game Manager，Switch 游戏文件整理工具 | <https://github.com/ffhome/NSGManager> |
| `steamcloudfilemanager` | 跨平台 Steam 云存档管理工具，支持查看、下载、上传和删除云存档 | <https://github.com/Fldicoahkiin/SteamCloudFileManager> |
| `xboxdownload` | Xbox 下载助手，支持多平台游戏下载加速及 Steam / GitHub 访问修复 | <https://github.com/skydevil88/XboxDownload> |

> 注：`aseprite` 从私有仓库 `Jenision/aseprite-build` 拉取个人构建版本，仅限拥有该仓库访问权限的用户安装（需已登录 `gh` CLI、配置 `SCOOP_GITHUB_TOKEN` / `GITHUB_TOKEN` 环境变量或 Git Credential Manager）。

## 贡献指南

如需新增或更新 manifest，请复制 `bucket/app-name.json.template` 为 `bucket/<app-name>.json`，并参考 [Scoop App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) 规范编写。
