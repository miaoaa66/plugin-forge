# plugin-forge-browser

Plugin Forge 的浏览器插件形态：点击工具栏图标，在新标签页打开插件内核（首页 / 关于 / 变量格式转换示例工具）。**Chrome / Edge / Firefox** 可用（MV3）。

## 打包

```bash
cd plugin-forge-browser
npm install
npm run package           # 同时出 Chromium 与 Firefox 两份产物
npm run package:chrome    # 只出 Chromium
npm run package:firefox   # 只出 Firefox
```

产物：

- `dist/` + `plugin-forge-browser-<version>.zip` —— Chromium 版（Chrome / Edge）
- `dist-firefox/` + `plugin-forge-browser-<version>.xpi` —— Firefox 版

两份产物的 Web 内容完全相同，差别只在 `manifest.json`：Chromium 用 `background.service_worker`，Firefox 用事件页 `background.scripts`，且 Firefox 需要 `browser_specific_settings.gecko`。版本号取自 `../plugin-forge/package.json`，打包时自动写入 manifest。

`background.js` 一份通用 —— `chrome.action.onClicked`、`chrome.tabs.create`、`chrome.runtime.getURL` 在 Firefox 上都有对应实现（Firefox 把 `chrome.*` 作为 `browser.*` 的回调式别名提供）。

## 安装 —— Chrome / Edge

1. 地址栏打开 `chrome://extensions`（Edge 为 `edge://extensions`）。
2. 打开右上角「开发者模式」。
3. 点「加载已解压的扩展程序」，选择 `dist/` 目录。
4. 点击浏览器工具栏的 Plugin Forge 图标，即可在新标签页打开内核。

> 提示：zip 分发包需先解压，再按第 3 步加载解压后的目录。

## 安装 —— Firefox

Firefox 正式版**强制附加组件签名**，没有「加载已解压的扩展程序」入口，分两种情况。

**临时使用（无需签名，重启失效）**

1. 地址栏打开 `about:debugging#/runtime/this-firefox`。
2. 点「临时载入附加组件…」。
3. 选择 `dist-firefox/manifest.json`（注意是选 manifest 文件，不是选目录）。
4. 点击工具栏的 Plugin Forge 图标即可打开内核。Firefox 重启后需重新载入。

**长期使用（需签名）**

打包产出的 `.xpi` 是**未签名**的，双击安装会弹「此附加组件无法安装，因为它未通过验证」。Firefox 正式版不提供关闭签名校验的开关（该 pref 只对 Developer Edition / Nightly 生效），必须先签名，二选一：

*方式一：网页上传（不需要 API key）*

1. 打开 <https://addons.mozilla.org/developers/addon/submit/distribution>。
2. 选「On your own」（自分发 / unlisted），上传 `plugin-forge-browser-<version>.xpi`。
3. 审核通过后下载签名版 xpi，即可安装。

*方式二：命令行签名*

在 <https://addons.mozilla.org/developers/addon/api/key/> 生成密钥后设置环境变量（只需设一次），再执行签名脚本：

```bash
# bash / Git Bash
export WEB_EXT_API_KEY="user:xxxxx:xxx"
export WEB_EXT_API_SECRET="xxxxxxxx"
# PowerShell
$env:WEB_EXT_API_KEY="user:xxxxx:xxx"
$env:WEB_EXT_API_SECRET="xxxxxxxx"

npm run sign:firefox
```

签名后的 xpi 输出到 `web-ext-artifacts/`，那个文件才能装进正式版 Firefox。

> 产物是压缩过的 bundle，AMO 审核通常要求补交可读源码（`--upload-source-code` 或网页端上传源码 zip），附上仓库源码并注明构建命令 `npm run build`。仅本地调试不必签名，用上面的 `about:debugging` 临时载入即可。

## 发布前必须改的两处

`manifest.firefox.json` 里这两项是模板占位值，做自己的插件时务必替换：

```json
"browser_specific_settings": {
  "gecko": {
    "id": "plugin-forge@example.com",   // 改成全局唯一的 ID，如 my-tools@yourdomain.com
    "strict_min_version": "140.0",
    "data_collection_permissions": { "required": ["none"] }
  }
}
```

- **`gecko.id`**：AMO 首次上传后**永久不能修改**，且全局唯一，直接用模板值会导致上传被拒。格式为邮箱形式的字符串即可（不必是真实邮箱）。
- **`data_collection_permissions`**：自 2025-11-03 起新扩展提交 AMO 必须声明。不收集任何数据就写 `["none"]`；若日后上传用户数据，需按 Mozilla 分类如实填写。
- `strict_min_version: 140` 是 ESR 基线，也是 `data_collection_permissions` 生效的最低版本。

## 常见改造点

**用了 wasm（pdf.js / ffmpeg.wasm 等）**：MV3 默认 CSP 不允许实例化 wasm，两个 manifest 都要加：

```json
"content_security_policy": {
  "extension_pages": "script-src 'self' 'wasm-unsafe-eval'; object-src 'self'"
}
```

这串在 Chromium 与 Firefox 下都合法（Firefox MV3 的 `extension_pages` 只允许 `'self'` / `'none'` / `'wasm-unsafe-eval'`）。

**用了 `offscreen`、`sidePanel`、`identity.getAuthToken` 等 Chromium 专有 API**：Firefox 无对应实现，需要用特性检测降级，或改用 `sidebar_action`（对应 `sidePanel`）。构建期裁剪功能可参照 `plugin-forge-vscode/scripts/sync-webview.js` 的做法。

## 本地校验 Firefox 版

```bash
npx web-ext lint --source-dir dist-firefox   # AMO 同款静态校验
npx web-ext run  --source-dir dist-firefox   # 起临时 Firefox 配置调试
```
