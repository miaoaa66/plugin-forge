# Plugin Forge

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://gitee.com/miaoaa66/plugin-forge)

一套 Web 内核、四种形态交付的**多平台插件开发模板**：用它快速搭建自己的插件项目，一次开发，同时产出 Web 应用、浏览器插件、VSCode 插件与 uTools 插件。所有形态共享同一份 Web 内核，本地运行、数据不上传：

| 形态 | 说明 | 目录 | 详细文档 |
| --- | --- | --- | --- |
| **Web 应用** | Vue 3 + Vite + Element Plus 纯前端内核，浏览器直接使用 | `plugin-forge/` | [Web 内核说明](./plugin-forge/README.md) |
| **浏览器插件** | Chrome / Edge / Firefox 扩展（MV3），点击工具栏图标在新标签页打开内核 | `plugin-forge-browser/` | [浏览器插件说明](./plugin-forge-browser/README.md) |
| **VSCode 插件** | 嵌入底部面板 / 主侧边栏 / 辅助侧边栏（VSCode ≥ 1.85） | `plugin-forge-vscode/` | [使用说明](./plugin-forge-vscode/README.md) · [发布说明](./plugin-forge-vscode/README.md#发布到-marketplace) |
| **uTools 插件** | 搜索框输入 `plugin-forge` / `forge` / `插件模板` / `plugin` 唤起（uTools ≥ 5.0） | `plugin-forge-utools/` | [uTools 插件说明](./plugin-forge-utools/README.md) |

模板内置三个页面作为示例骨架：首页、关于、变量格式转换。开发者可参照「变量格式转换」页扩充自己的工具。

## 打包与本地安装

模板不提供预打包的 Release 下载，克隆仓库后在本地打包即可得到各形态安装包。文件名中的 `<version>` 即版本号（当前模板为 `1.0.0`），产物命名与对应形态如下：

| 安装包（本地打包生成） | 对应形态 / 环境 | 怎么用 | 详解 |
| --- | --- | --- | --- |
| `plugin-forge-vscode-<version>.vsix` | VSCode 插件（VSCode ≥ 1.85） | 扩展面板右上角 `…` →「从 VSIX 安装…」选择该文件；或命令行 `code --install-extension plugin-forge-vscode-<version>.vsix` | [VSCode 插件说明](./plugin-forge-vscode/README.md) |
| `plugin-forge-browser-<version>.zip` | 浏览器插件 · Chrome / Edge | 解压后打开 `chrome://extensions`（Edge 为 `edge://extensions`）→ 开启「开发者模式」→「加载已解压的扩展程序」→ 选择解压出的目录（根目录含 `manifest.json`） | [浏览器插件说明](./plugin-forge-browser/README.md) |
| `plugin-forge-browser-<version>.xpi` | 浏览器插件 · Firefox | 与 zip 同源、**未签名**，Firefox 正式版不能直接安装：临时调试用 `about:debugging#/runtime/this-firefox` 载入 `dist-firefox/manifest.json`；长期使用需提交 AMO 签名或 `npm run sign:firefox` 签名后安装 | [Firefox 安装说明](./plugin-forge-browser/README.md) |
| uTools `dist/` → `.upxs`（需开发者工具生成） | uTools 插件（uTools ≥ 5.0） | 命令行无法生成 `.upxs`：uTools 开发者工具 → 工程选 `plugin-forge-utools/dist/plugin.json` →「打包」；离线安装：复制 `.upxs` 按 `Alt + Space` 粘贴 →「安装插件应用」，或选中文件按鼠标中键呼出超级面板 →「安装插件应用」 | [uTools 插件说明](./plugin-forge-utools/README.md#安装-upxs) |
| Web 静态文件（`dist/`） | Web 应用 / 源码 | Web 版无独立安装包：`cd plugin-forge && npm install && npm run build`，把 `dist/` 部署到任意静态托管，或 `npm run dev` 本地使用 | [Web 应用说明](./plugin-forge/README.md) |

> 仓库根目录可一键打包全部形态：`npm run release`，产物收集在 `release/v<版本>/`（见下方「版本号与发版」）。发布前自测、商店上架与版本回滚见各子目录 README。

## 快速开始

环境要求：Node.js `^22.18.0 || >=24.12.0`（与各包 `engines` 一致）。

```bash
cd plugin-forge
npm install
npm run dev      # 开发服务器（端口 7011）
npm run build    # 构建生产版本（dist/）
```

各形态的打包产物、本地安装与商店上架流程见对应子目录文档：

- 浏览器插件：[打包与本地安装](./plugin-forge-browser/README.md#打包) · [发布到商店（Chrome / Edge / Firefox）](./plugin-forge-browser/README.md#发布到商店)
- VSCode 插件：[使用与打包](./plugin-forge-vscode/README.md) · [发布到 Marketplace](./plugin-forge-vscode/README.md#发布到-marketplace)
- uTools 插件：[打包 `.upxs` 与发布到插件市场](./plugin-forge-utools/README.md#发布到插件市场)

## 版本号与发版

以 `plugin-forge/package.json` 的 `version` 为唯一基准，其余位置的版本号由仓库根目录脚本统一写入，不再手改（覆盖各子包 `package.json` / `package-lock.json`、仓库根 `package.json`、两份浏览器 manifest、uTools `plugin.json`、文档站 `package.json` 与 README 版本引用，共 15 处，清单见 `scripts/lib/version-targets.mjs`）。在仓库根目录执行（只依赖 Node，无需先 `npm install`）：

```bash
npm run bump -- 1.1.0   # 升版：基准与全仓版本号统一改为 1.1.0（只允许递增）
npm run bump            # 同步：以基准为准修复漂移（如某个子包漏改）
npm run bump:check      # 校验：只检查是否漂移，有漂移时退出码为 1

npm run release         # 一键打包：浏览器插件 zip + xpi、VSCode 插件 vsix，并组装 uTools dist/
```

`npm run release` 先校验全仓版本号一致与各包依赖，再依次调用各形态既有打包脚本（Web 内核只构建一次），最后把安装包收集到 `release/v<版本>/` 并生成 `MANUAL_STEPS.md` 人工收尾清单。可加 `--only=browser|utools|vscode` 只打部分形态，`--with-docs` 顺带构建文档站。

各商店均要求新版本号严格大于上一版，漏改会被拒。仍无法自动化的只有：uTools 开发者工具里「打包」与「发布版本」两处版本号需手动填写新版本（两处互不关联，也不读 `plugin.json`），以及各商店的网页上传。

## 文档站

`plugin-forge-doc/` 是基于 VitePress 的使用文档，介绍四种形态、模板结构以及如何扩展新工具：

```bash
cd plugin-forge-doc
npm install
npm run docs:dev       # 本地预览
npm run docs:build     # 构建静态站点（产物 docs/.vitepress/dist/）
```

## 目录结构

```
plugin-forge/
├── plugin-forge/          # Web 内核（Vue 3 + Vite + Element Plus）
├── plugin-forge-browser/  # 浏览器插件（Chrome / Edge / Firefox，MV3）
├── plugin-forge-vscode/   # VSCode 插件（README 含 Marketplace 发布说明）
├── plugin-forge-utools/   # uTools 插件（plugin.json + Web 嵌入）
├── plugin-forge-doc/      # 文档站点（VitePress）
├── scripts/               # 仓库级脚本：版本号同步（bump-version.mjs）、一键打包（release.mjs）
├── package.json           # 仓库级命令入口：bump / bump:check / release
├── release/               # 打包产物副本（npm run release 生成，git 忽略）
├── LICENSE
└── README.md
```

## 仓库说明

本项目**主仓库位于 Gitee**，GitHub 为自动单向同步的只读镜像。

1. 你可以自由 Fork GitHub 上的代码副本，但所有代码提交、Bug 反馈、功能建议、Pull Request，请前往 Gitee 主仓库。
2. GitHub 仓库所有文件由 Gitee 自动同步覆盖，任何在此处的手动修改都会丢失。

- 主仓库地址：<https://gitee.com/miaoaa66/plugin-forge>
- 问题反馈：<https://gitee.com/miaoaa66/plugin-forge/issues>（Bug 反馈与功能建议统一在此处理）

## 技术栈

- **Web 内核**：Vue 3.5 / Vite 8 / Pinia / Element Plus / Vue Router
- **浏览器插件**：WebExtensions MV3（Chromium 用 service worker，Firefox 用事件页）
- **VSCode 插件**：TypeScript + esbuild（扩展端）/ @vscode/vsce（打包）
- **uTools 插件**：plugin.json（uTools 清单）+ uTools 开发者工具（v5.0.0+ 打包为加密签名的 `.upxs`；官方未提供命令行打包工具）

## 实践项目

- [miaoaa-tools](https://gitee.com/miaoaa66/miaoaa-tools)（[GitHub 镜像](https://github.com/miaoaa66/miaoaa-tools)）：基于本模板开发的本地离线开发工具集合

## 许可证

[MIT](./LICENSE)
