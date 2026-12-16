# VSCode 插件

`plugin-forge-vscode/` 把 Plugin Forge 内核嵌入 VSCode，作为多平台插件开发模板的 VSCode 形态。

## 使用方式

安装后默认显示在**底部面板**（与「输出 / 终端 / 问题」同一栏，多出一个「Plugin Forge」标签），点击即可打开。

也可以把视图**拖到主侧边栏**或**辅助侧边栏**（VSCode 1.85+）使用：

- 在面板 tab 上右键 → **Move to** → Primary Side Bar / Secondary Side Bar
- 或直接拖动 tab

命令面板：`Plugin Forge: 打开`

## 开发与打包

```bash
npm install        # 安装依赖
npm run package    # 构建 plugin-forge 并打包成 .vsix
npm run sync       # 仅重新构建 / 拷贝 webview 产物（不打包）
npm run build      # 仅重新打包扩展端 TS
```

打包产物为 `plugin-forge-vscode-<version>.vsix`，在 VSCode 扩展面板「从 VSIX 安装」即可（[官方说明](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace#_install-from-a-vsix)）。

开发调试：用 VSCode 打开本目录，按 **F5** 启动 Extension Development Host（已配好 `.vscode/launch.json`；官方教程：[Your First Extension](https://code.visualstudio.com/api/get-started/your-first-extension)）。

## 发布到 Marketplace

2026-12-01 起 Azure DevOps 全局 PAT 已停用；现可通过网页上传 `.vsix`、GitHub Actions Trusted Publishing（`vsce publish --oidc`，[官方介绍](https://developer.microsoft.com/blog/trusted-publishing-visual-studio-marketplace/)）或 Azure Pipelines 托管身份发布，规则以 [官方文档](https://code.visualstudio.com/api/working-with-extensions/publishing-extension) 为准。本项目 `publisher` 为 `miaoaa`，`package.json` 已声明 `repository`（Gitee 主仓）；版本号由仓库根目录 `npm run bump -- <X.Y.Z>` 统一写入，README 中链接与图片须为绝对 https 地址；维护细节见仓库 [plugin-forge-vscode/README.md](https://gitee.com/miaoaa66/plugin-forge/blob/master/plugin-forge-vscode/README.md)。

## 系统要求

- VSCode **1.85** 及以上（辅助侧边栏从该版本开始支持）
- 无运行时依赖，所有资源打包在扩展内

## 能力桥接与受限差异

由于 VSCode Webview 的沙箱限制（官方 [Webview 指南](https://code.visualstudio.com/api/extension-guides/webview)），部分浏览器能力不可用，扩展做了如下适配：

| 功能 | 状态 | 说明 |
| --- | --- | --- |
| 文件下载 | ✅ 桥接 | 通过系统保存对话框，扩展端写入文件 |
| 文件上传 / 拖拽 | ✅ 桥接 | 通过系统打开对话框，扩展端读取后回传 |
| 剪贴板 | ✅ 桥接 | 走扩展端 `env.clipboard` |
| 路由、主题、菜单搜索 | ✅ 完全可用 | 无需改动 |
| 全屏按钮 | 🚫 已移除 | Webview 内 `requestFullscreen` 不可用 |

### 与 Web 版差异

本扩展相对 Web 内核移除了以下功能（因 Webview 沙箱限制）：

- **全屏按钮**：各视图右上角的全屏按钮
