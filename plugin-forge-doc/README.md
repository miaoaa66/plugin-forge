# plugin-forge-doc

Plugin Forge 的文档站点，基于 [VitePress](https://vitepress.dev) 构建，介绍四种形态、模板结构以及如何扩展新工具。

## 本地开发

```bash
cd plugin-forge-doc
npm install
npm run docs:dev       # 本地预览（热更新）
npm run docs:build     # 构建静态站点，产物在 docs/.vitepress/dist/
npm run docs:preview   # 预览构建产物
```

## 内容结构

```
docs/
├── index.md            # 首页
├── guide/              # 四种形态说明
│   ├── overview.md     # 项目总览与形态对比
│   ├── web.md          # Web 应用
│   ├── browser.md      # 浏览器插件
│   ├── vscode.md       # VSCode 插件
│   └── utools.md       # uTools 插件
├── public/             # 静态资源
└── .vitepress/         # 站点配置（config.mts 中含导航与侧边栏）
```

## 修改文档

- **形态说明**：编辑 `docs/guide/` 下对应文件；各形态更细的打包、安装、上架流程以仓库各子目录的 README 为准；
- **新增页面**：在 `docs/` 下新建 `.md`，并在 `docs/.vitepress/config.mts` 的 `sidebar` 中登记链接。

## 许可证

[MIT](../LICENSE)
