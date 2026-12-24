# 芯标通 ReliStand · 在线标准目录通道

本仓库是安卓应用 **芯标通 ReliStand** 的在线目录更新源，只存放标准索引数据（JSON），不存放任何标准正文 PDF。

## 文件

| 文件 | 说明 |
| --- | --- |
| `manifest.json` | 版本清单：数据版本号、条目数、目录文件大小与 SHA-256、更新说明 |
| `catalog.json` | 完整目录包：`standards`（188 部标准/规范）+ `sources`（专题包、领域、试验入口、GitHub 精选源） |
| `README.md` | 本说明 |

## App 如何更新

- 仓库位置：`https://github.com/llwwzzhh/winj/tree/main/relistand-catalog`
- 默认通道：`https://api.github.com/repos/llwwzzhh/winj/contents/relistand-catalog/manifest.json`（App 读取 `Accept: application/vnd.github.raw+json`）
- 备用镜像：`https://raw.githubusercontent.com/llwwzzhh/winj/main/relistand-catalog/manifest.json`、`https://cdn.jsdelivr.net/gh/llwwzzhh/winj@main/relistand-catalog/manifest.json`
- App 启动时（默认开启，每 6 小时最多一次）或手动点「我的 → 标准目录更新」检查清单；发现 `dataVersion` 更高时拉取 `catalog.json`，校验 SHA-256 与条目数后应用；可随时「恢复内置目录」。
- 也可在 App 内把更新源改为自建镜像（指向任意 `manifest.json`，`catalog.json` 放在同目录）。

## 如何发布新版本

1. 修改 `build/catalog_*.py` 中的标准条目（或在 `build/catalog_notes.json` 写入本次更新说明），把 `build/make_data.py` 顶部的 `DATA_VERSION` 递增（例如 `2026.12.22` → `2026.12.29`）。
2. 运行 `python build/make_data.py`，生成 `dist/catalog/` 下的三个文件。
3. 运行 `python build/publish_update.py`（默认推送到 `llwwzzhh/winj` 的 `relistand-catalog/` 目录；需要 `GITHUB_TOKEN`，或在 WorkBuddy 会话内使用 GitHub 连接器），脚本会推送并校验。
4. 也可以在 GitHub 网页端直接上传覆盖 `manifest.json` 与 `catalog.json`。

## 数据说明

数据版本：`2026.12.24.1` · 数据日期：`2026-12-24` · 条目：188 部（AEC 37 / JEDEC 42 / GB·GB-T 48 / JJG·JJF 22 / MIL 13 / IEC 10 / ASTM 2 / UL 1 / NASA 1 / ECSS 6）。

目录为工程师整理的检索索引，标准正文版权归各标准组织所有；正式试验、认证与报告引用前请以官方现行版原文为准。
