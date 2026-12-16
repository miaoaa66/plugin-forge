# uTools 插件

`plugin-forge-utools/` 是 Plugin Forge 的 **uTools 插件形态**：在 uTools 搜索框输入关键词，回车后以独立窗口打开插件内核。

> **重要**：uTools **v5.0.0 起**将安装包格式升级为 **`.upxs`**（加密 + 开发者信息签名），任何普通 zip 工具生成的 `.upx` 在 v5.0.0 及之后版本均不会被识别为插件安装包。`.upxs` 只能由「uTools 开发者工具」图形界面打包生成，官方未提供命令行打包工具。

> 官方参考：[uTools 开发者文档](https://u-tools.online/docs/developer/basic/getting-started.html)。

## 目录结构

```
plugin-forge-utools/
├── package.json
├── plugin.json        # uTools 插件清单（开发者工具入口）
├── preload.js         # 预加载脚本（剪贴板兜底 + 扩展点）
├── scripts/
│   └── package.js     # 组装 dist/
└── dist/              # 核心交付物：开发者工具打 .upxs 时会原样打包
    ├── plugin.json
    ├── preload.js
    ├── logo.png
    ├── index.html
    └── assets/
```

## 打包（生成 dist/）

```bash
cd plugin-forge-utools
npm install     # 当前 package.json 无第三方依赖，此步仅做幂等校验
npm run package # 构建 plugin-forge Web → 组装 dist/（不再产出 .upx）
```

- `--no-build` 跳过 Web 构建（复用 `plugin-forge/dist` 现有产物）

## 打包 .upxs

`.upxs` 只能由「uTools 开发者工具」打包（无命令行工具），步骤以官方文档为准：[打包为离线安装包](https://u-tools.online/docs/developer/basic/offline-plugin.html)。

本项目对应操作：开发者工具新建项目 → 选择 `plugin-forge-utools/dist/plugin.json` → 开启运行自测（退出后可在 uTools 搜索框输入 `plugin-forge` / `插件模板` 测试）→「打包」并填写与仓库根目录一致的版本号，产物另存为 `plugin-forge-utools-<version>.upxs`。

## 安装 .upxs

以官方 FAQ 为准：[如何离线安装插件应用](https://www.u-tools.cn/plugins/topic/48)（复制 `.upxs` 后 `Alt + Space` 粘贴安装；开启了超级面板的也可选中文件按鼠标中键安装）。

## 使用

在 uTools 搜索框输入 `plugin-forge` / `forge` / `插件模板` / `plugin`（中文支持拼音及首字母），回车即打开插件内核。

## 发布到插件市场

以官方文档为准：[发布到应用市场](https://u-tools.online/docs/developer/basic/publish-plugin.html)。本项目注意点：`plugin.json` 版本由仓库根目录 `npm run bump -- <X.Y.Z>` 写入，开发者工具里打包与发布两处版本号互不关联（也不读 `plugin.json`），需手动填写同一版本；静态资源须全部打包在 `dist/` 内；出错只能发新版本覆盖（官方未提供回滚），建议保留各版本 `.upxs` 以便本地回退。协议与下线规则见 [uTools 开发者协议](https://u.tools/docs/dev.html)。详见仓库 [plugin-forge-utools/README.md](https://gitee.com/miaoaa66/plugin-forge/blob/master/plugin-forge-utools/README.md)。

## 命名与图标

沿用仓库约定：插件名 `Plugin Forge`、logo 取自 `plugin-forge/src/assets/imgs/logo.png`。字段说明见官方 [plugin.json 说明](https://u-tools.online/docs/developer/information/plugin-json.html)。

## 受限能力

与 Web 版功能一致，仅剪贴板实现方式不同：`preload.js` 在 `navigator.clipboard.writeText` 失败时回退到 `utools.copyText`，并预留 `utools.onPluginEnter` 扩展点。详见官方 [preload 文档](https://u-tools.online/docs/developer/information/preload.html)。
